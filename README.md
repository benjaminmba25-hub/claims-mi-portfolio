# Claims Operations MI Pack (Synthetic Data)

This repo demonstrates an MI/BI analyst-style deliverable for an insurance claims operation:
- Synthetic dataset generation (claims, status history, payments, adjusters)
- KPI glossary + MI logic (SLA, backlog, ageing, throughput)
- Power BI dashboard exports (screenshots/PDF)
- SQL schema + example analysis queries (SQLite-friendly)

## Live portfolio site
Enable GitHub Pages and view:
- `/docs/index.html`
- `/docs/claims-mi-pack.html`

## Tech
- SQL (SQLite)
- Power BI (dashboard exports in `/docs/assets`)
- Python (data generation)

## How to run (generate data)
1. Create a virtual env (optional)
2. Install Python 3.10+
3. Run:

```bash
python src/generate_claims_data.py --rows 20000 --seed 42
