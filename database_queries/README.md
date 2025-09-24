# 🧠 SQL via Python: NYC School Data Exploration

**Goal:** Run SQL against a PostgreSQL database *from Python* to analyze NYC school patterns (boroughs, demographics, safety). Produce a clean, reproducible notebook with queries, results, and insights.

---

## 🗃️ Tables You’ll Use
- `high_school_directory` — names, locations, types, programs  
- `school_demographics` — enrollment, ELL, FRPL, disabilities  
- `school_safety_report` — incident counts by type/location  

---

## 🧰 Environment
- Python 3.10+ 
- Jupyter / Notebook
- Packages: `pandas`, `numpy`, `matplotlib`, `psycopg2`

Quick setup:
```bash
python -m venv .venv
source .venv/bin/activate
pip install jupyter pandas numpy matplotlib psycopg2 python-dotenv
```

---

## 🔌 Connect to the Database

```
conn = psycopg2.connect(
    dbname="",
    user="",
    password="",
    host="",
    port="",
    sslmode="require"  
)
cur = conn.cursor()
```

---

## ▶️ How to Run

1. Open **Jupyter** in the repo root.
2. Create analysis.ipynb.
3. Confirm the DB connection works.
4. Write queries → fetch into DataFrames → analyze/visualize → summarize insights.
5. Keep the notebook re-runnable from a clean kernel.

---

## 🔍 Tasks Checklist

- [ ] **Connect to Postgres**.
- [ ] **Profile tables**: row counts, key columns, null checks.
- [ ] **Write joins** across directory/demographics/safety.
- [ ] **Answer business questions** (see below) with grouped results.
- [ ] **Document assumptions** (keys used, filters, outlier handling).
- [ ] **Insights**: (bullets/paragraph).

---

## 🧪 Suggested Questions

- Schools by **borough** × **grade span** (or type).
- **Incidents per 1,000 students** by school and by borough.
- Top **incident types** overall and by borough.
- Demographic correlations (e.g., incidents vs. enrollment bands).
- **Data quality**: missing/duplicate keys (e.g., DBN / school_id).