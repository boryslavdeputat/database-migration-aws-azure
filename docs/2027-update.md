# 2027 update: migrating data estates for AI

This update extends the existing guides in this repository (`docs/HOMOGENEOUS.md`, `docs/HETEROGENEOUS.md`, `docs/AWS_DMS.md`, `docs/AZURE_DMS.md`, and `docs/CUTOVER.md`) for a workload those guides did not cover: databases that now feed retrieval augmented generation (RAG), semantic search, and other AI consumers. The core migration sequence is unchanged (schema first, data second, CDC until cutover), but the target, the validation, and the rollback plan all change when embeddings and AI consumers are part of the estate.

## 1. Treat vector extensions as a first class migration target

Do not treat a vector store as an afterthought that gets rebuilt after cutover. Inventory it during assessment, alongside the relational schema.

Actionable steps:

- Inventory every embedding column, vector index, and external vector store before choosing a method. Record the source engine and version, the embedding model name and version, the vector dimension, the distance metric (cosine, inner product, or L2), and the index type in use.
- For PostgreSQL targets, plan the `pgvector` extension explicitly: enable the extension in the target before the schema load, confirm the managed service tier supports the version you need (for example on Amazon RDS for PostgreSQL, Aurora PostgreSQL, or Azure Database for PostgreSQL Flexible Server), and recreate indexes as `hnsw` or `ivfflat` after the bulk load rather than migrating them row by row.
- Decide dimension and metric before DMS or Azure DMS tasks are built. A dimension mismatch is a schema change, not a data conversion, and SCT will not fix it for you. If the target dimension differs from the source, route that column through the embedding regeneration work in section 3, not through replication.
- For heterogeneous moves such as Oracle or SQL Server to PostgreSQL, treat application code that performs similarity search as part of the heterogeneous conversion work already noted in `docs/HETEROGENEOUS.md`. Query syntax, filtering on metadata, and hybrid search (vector plus keyword) usually need application changes, and those changes often dominate the timeline.
- Load order: schema and extensions first, relational data and CDC second, vector indexes last. Building an HNSW index during the full load slows the load and can exhaust maintenance memory on the replication instance.

## 2. Migrate RAG corpora online, with chunk identity preserved

A RAG corpus is not just a table. It is documents, chunks, embeddings, and the metadata that ties a chunk back to a source document, a permission set, and a freshness timestamp. Losing that linkage during migration breaks retrieval even when row counts match.

Actionable steps:

- Freeze and record a corpus manifest before migration: document ID, chunk ID, chunk ordinal, source URI, content hash, embedding model version, and last updated timestamp for every chunk. Store the manifest outside both databases so it survives a rollback.
- Prefer online migration for corpora that change in production: AWS DMS full load plus CDC, or Azure DMS online migration, following the patterns in `docs/AWS_DMS.md` and `docs/AZURE_DMS.md`. Watch `CDCLatencySource` and `CDCLatencyTarget` for the chunk tables specifically, not only for the whole task, because large text and embedding columns are usually the slowest tables in the task.
- Keep chunk IDs stable across the migration. If the target generates new IDs, maintain a source ID to target ID mapping table and keep it until the retention window in `docs/CUTOVER.md` closes. Rewriting IDs without a mapping makes golden set validation in section 5 impossible to compare.
- Handle large text and JSON metadata with the LOB tradeoffs already noted in `docs/AWS_DMS.md`. Test limited LOB mode against your largest real chunk, not a sample row: truncated chunk text still produces a valid looking embedding pipeline, but retrieval quality drops silently.
- Keep the source corpus read only and queryable during a parallel run. AI consumers should be able to fall back to the source index until retrieval validation passes, in the same way `docs/HETEROGENEOUS.md` recommends a parallel run and shadow traffic for application changes.

## 3. Plan embedding regeneration as its own project, with cost and version control

Embeddings are derived data, but regenerating them is neither free nor instant. A model version change, a dimension change, or a chunking change invalidates every stored vector, and in 2027 planning that regeneration has to be scheduled and budgeted like the data migration itself.

Actionable steps:

- Record the trigger for regeneration in the migration plan: model end of life, a new model version, a dimension change, a distance metric change, or a chunk size and overlap change. Each trigger has a different blast radius, so name exactly one primary trigger per migration.
- Estimate cost before committing: number of chunks multiplied by tokens per chunk gives the embedding input volume. Price that volume against the target model, add a rerun allowance for failed batches, and record the estimate in `templates/db-migration-plan.md` next to RPO and RTO.
- Never mix embedding model versions in one index that serves production queries. Build the new embeddings in a separate column or a separate table, backfill in batches, build a separate index, and switch consumers by configuration. Mixing versions makes distance scores incomparable and makes rollback ambiguous.
- Backfill in resumable batches keyed by chunk ID, with progress, failure count, and cost per batch logged. A regeneration job that cannot resume will be restarted from zero on the first throttling error, which is the most common way these projects overrun.
- Keep the old embeddings until validation in section 5 passes and the retention window closes. Storage for one extra vector column is almost always cheaper than regenerating the old model version again after a failed cutover.
- Add these fields to the migration plan template when you copy it for a project: embedding model and version (source and target), dimension (source and target), chunking strategy, estimated regeneration token volume and cost, and the batch backfill owner.

## 4. Update DMS and SCT practice for AI estates

The existing tooling guidance in this repository still applies. What changes in 2027 practice is what you assess and what you test before the full load.

Actionable steps:

- Run AWS SCT (or the Azure assessment path in `docs/AZURE_DMS.md`) for the relational schema as before, then run a separate manual assessment for everything SCT does not convert: vector indexes, similarity search queries, stored procedures that call embedding or inference endpoints, and application side embedding pipelines. List these as explicit work items, not as conversion warnings to be reviewed later.
- Assess feature parity for the specific vector features you use, not only for the engine pair: index types, maximum dimension supported by an index, filtered vector search, and half precision or binary vector support differ between services and tiers. Confirm parity on the exact target tier you will pay for.
- Build DMS endpoints and tasks per workload class: one task for transactional tables, a separate task for chunk and embedding tables. The large column profile of embedding tables distorts latency and throughput tuning for small transactional tables when they share a task and a replication instance.
- Size the replication instance and target storage for the index build phase, not only for the load phase. Vector index builds are memory and IOPS heavy, and an instance sized only for CDC will stall at the final step of the plan.
- Keep the network path private where possible, as `docs/AZURE_DMS.md` already recommends, and extend that to the embedding provider endpoint used during backfill. Regeneration traffic that leaves the private network is both a cost item and a data governance item, so route it through private endpoints or VPC and VNet integration where the provider supports it, and log which path was used.
- Test with production shaped data: a small sample will not expose LOB truncation, index build memory pressure, or CDC lag on wide embedding rows. Use a full volume rehearsal for any corpus above a few hundred thousand chunks.

## 5. Validate cutover for AI consumers, not only for row counts

The cutover steps in `docs/CUTOVER.md` end with row counts and business checksums. That is necessary, and `scripts/rowcount_compare.py` with `examples/source_counts.csv` and `examples/target_counts.csv` still covers it, but it is not sufficient when the consumer is a retrieval system. Equal row counts can hide stale embeddings, mixed model versions, or broken metadata filters.

Actionable steps:

- Build a golden set before migration: 50 to 200 real questions or search queries, each with the expected document or chunk IDs and, where known, the expected answer source. Freeze the set and its expected results against the source system. Do not generate the golden set from the target after migration, because that makes the test pass by definition.
- Run the golden set against both source and target during the parallel run. Compare recall at K, the overlap of the top K chunk IDs, and the rank of the first expected result. Set a pass threshold before the test (for example, no regression beyond an agreed percentage on recall at K) and treat missing the threshold as a cutover blocker, not as a tuning note.
- Add AI specific checks to the cutover checklist in `docs/CUTOVER.md`, after the existing lag equals zero step and before promoting the target: embedding model version is uniform in the target index, vector dimension matches the application configuration, null embedding count is zero for published chunks, metadata filters (tenant, permission, language, date) return the same result counts on source and target, and a sample of similarity queries returns neighbours with comparable distance scores.
- Validate the application configuration, not only the data: embedding model name, dimension, and query endpoint are usually set in application config or secrets. A correct database with a stale dimension setting in the application fails every query after cutover.
- Keep the rollback path AI aware. Rollback means pointing consumers back to the source index and the source embedding configuration together. Switching the database connection string without switching the embedding configuration, which is all the current cutover guide describes, is a partial rollback.
- After promotion, monitor retrieval signals alongside database signals for the retention window: zero result query rate, latency of similarity search, CDC or replication lag if dual write continues, and user reported answer quality. Keep the source read only retention window from `docs/CUTOVER.md` open until those signals are stable, not only until row counts match.

## 6. Sequence for a combined migration and model upgrade

When a cloud migration and an embedding model upgrade land together, do them as two testable steps in one programme, not as one big bang.

1. Migrate the estate as is: same model, same dimension, same chunking, using sections 1, 2, and 4. Validate with the golden set in section 5.
2. Cut over consumers to the migrated estate and let the retention window run.
3. Regenerate embeddings with the new model in a separate column or table, per section 3, and build a separate index.
4. Run the same golden set against the new embeddings and compare against the frozen source baseline, not against memory of how results looked.
5. Switch consumers to the new index by configuration, keep the previous index queryable, and only drop the old embeddings after the second retention window closes.

This sequence costs one extra index build, but it means a retrieval regression can always be attributed to either the migration or the model change, never to an unknown mix of both.
