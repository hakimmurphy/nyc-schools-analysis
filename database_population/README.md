# 🧮 Data Integration & Schema Design

**Goal:** Integrate a (messy) **SAT results** CSV into PostgreSQL by designing a minimal schema, cleaning the data in Python, and loading it via an idempotent script (safe to re-run).

---

## 📦 Data
- Example file: `cleaned_data.csv`

---

## 🧰 Environment
- Python 3.10+ (3.11 recommended)
- PostgreSQL 13+
- Packages: `pandas`, `numpy`, `SQLAlchemy`, `python-dotenv`

Quick setup:
```bash
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy SQLAlchemy python-dotenv jupyterlab
```

---

## dotenv
```
PGHOST=localhost
PGPORT=5432
PGDATABASE=nyc_training
PGUSER=your_username
PGPASSWORD=your_password
```

---

## 🔍 Tasks Checklist
- [ ] **Profile the CSV** (shape, columns, nulls, duplicates).
- [ ] **Normalize identifiers** (e.g., DBN casing/format) and map to school_id.
- [ ] **Type coercion** (numbers to int, blanks → NaN → None).
- [ ] **Outliers/invalids** (negative scores, impossible values).
- [ ] **Compute** sat_total_mean
- [ ] **Export** sat_results_clean.csv
- [ ] **Load** into Postgres