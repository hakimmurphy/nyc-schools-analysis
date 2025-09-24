# 🎉 Incident Analysis (Sheets First Pass)

**Goal:** Do a rapid exploration of the NYC Schools incidents sample in Google Sheets to answer core questions and spot data-quality issues.

---

## 📦 Data(small subset for onboarding)  

---

## 🔍 Questions to Answer
1. How many **unique schools** appear?
2. What is the **most frequent incident type**?
3. What **% of incidents occurred in the Bronx**?
4. Note **1–2 interesting findings/anomalies**

---

## 🧑‍🏫 in Google Sheets
1. Import `data/incidents_datasets/school-safety-report.csv`.
2. Clean headers (trim, `snake_case`), set data types.
3. Build quick pivots/filters or a summary table to answer the questions.

---

## ✅ What to Submit
- This `README.md` updated with:
  - A **view-only link** to your Google Sheet  
    > Share settings: “Anyone with the link → Viewer”
  - **Short answers** to the four questions (see template below).
- Keep this file in `incident_analysis/` (not in `data/`).

---

### 🔗 Google Sheets Link
[My Google Sheet](https://docs.google.com/spreadsheets/d/12rPpP1xPhZrwmxiem9DvwAPsU92OWMQrMqavNkmi-cg/edit?usp=sharing)


---

## 🧹 Data Quality Notes (checklist)
- [ ] Standardized borough names (e.g., `BRONX` → `Bronx`)
- [ ] Checked/removed obvious duplicates (by `DBN` + date if present)
- [ ] Flagged missing or malformed values (note columns)

---



