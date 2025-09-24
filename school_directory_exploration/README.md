# 🐍 Python Data Exploration (Notebook)

**Goal:** Use Python/Pandas to explore the **NYC High School Directory** and produce a tidy, well-commented notebook with basic cleaning, summaries, and a few visuals.

---

## 📦 Data
- File(s): `high-school-directory.csv`

---

## 🧰 Environment
- Python 3.10+ 
- Jupyter / Notebook
- Packages: `pandas`, `numpy`, `matplotlib`

Quick setup:
```bash
python -m venv .venv
source .venv/bin/activate
pip install jupyter pandas numpy matplotlib
```

## ▶️ How to Run
1. Open **Jupyter** in the repo root.
2. Create a notebook.
3. Save it in **`school_directory_exploration`**.
4. Run cells top-to-bottom; keep the notebook re-runnable from a clean kernel.

---

## 🔍 Tasks Checklist
- [ ] **Load & preview** the dataset (shape, head, info, nulls).
- [ ] **Clean column names** (e.g., to `snake_case`), standardize key text fields (trim/case).
- [ ] **Type fixes** (dates, numeric columns, categoricals as needed).
- [ ] **Filtering & grouping** to answer core questions (by borough, grade span, etc.).
- [ ] **Visualizations**.
- [ ] **Insights**: brief bullets/paragraph summarizing findings and data quality notes.

---

## 🧪 Suggested Questions
- Count of schools by **borough** and **grade span**.
- Any **missing/duplicate** keys (e.g., `DBN`, `school_id`)?
- Basic distribution(s): **enrollment**, **students_per_burrow**.

---

## 📈 Minimal Visuals (examples)
- Bar chart: schools by **borough**.

---

### Recommended Notebook Structure
1. **Title & context**
2. **Imports & settings**
3. **Load data**
4. **Cleaning** 
5. **EDA** 
6. **Visuals**
7. **Findings & data-quality notes**

---

## 📝 Tips
- Keep transformations **explicit** and **reversible**.
- Prefer `assign()` / small helper functions over long, stateful cells.
- When unsure about categories (e.g., **borough** casing), **standardize** and **note it**.
