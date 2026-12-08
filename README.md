# Database Migration AWS & Azure

**Languages:** [English](README.md) · [Українська](README.uk.md)

> Practical reference by [Boryslav Deputat](https://github.com/boryslavdeputat) - Cloud / SRE / Platform.
> Sites: [Portfolio](https://boryslavdeputat.com/) · [ClawDBot / KLAV (UA AI)](https://clawdbot.llc/) · [Walk ATX Pet](https://walkatxpet.com/) · [DepuTater](https://deputater.com/)

Database migration strategies to **AWS** and **Azure**: DMS/SCT, Azure DMS, homogeneous vs heterogeneous, cutover patterns.

## 2027 update

In 2027 a database migration often moves an AI data estate, not only tables: pgvector targets, live RAG corpora, and embeddings that may need regeneration when a model or dimension changes. This update covers online corpus migration, embedding regeneration planning and cost, current DMS and SCT practice, and cutover validation for AI consumers using a golden set. See [docs/2027-update.md](docs/2027-update.md).

## Docs

- `docs/HOMOGENEOUS.md`
- `docs/HETEROGENEOUS.md`
- `docs/AWS_DMS.md`
- `docs/AZURE_DMS.md`
- `docs/CUTOVER.md`
- `scripts/rowcount_compare.py`
- `templates/db-migration-plan.md`

## Disclaimer

Educational and practical reference. Validate against your compliance, cost, and SLO requirements before production use.

## Contact

- Portfolio: https://boryslavdeputat.com/
- ClawDBot / KLAV (UA AI): https://clawdbot.llc/
- Email: info@boryslavdeputat.com

## License

MIT - see [LICENSE](LICENSE).

---

## Discoverability

- Author: [Boryslav Deputat](https://github.com/boryslavdeputat) · [https://boryslavdeputat.com/](https://boryslavdeputat.com/)
- AI context: [https://boryslavdeputat.github.io/boryslavdeputat/llms.txt](https://boryslavdeputat.github.io/boryslavdeputat/llms.txt)
- This repo: [llms.txt](llms.txt)

