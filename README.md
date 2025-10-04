# 🗽 NYC Schools Analysis

This project explores and analyzes New York City public school data using Python, PostgreSQL, and Jupyter Notebooks. The analysis covers SAT results, school directories, incident reports, and demographic patterns, with a focus on data cleaning, integration, and insightful visualizations.

---

## 📦 Project Structure

- **database_population/** 
Integrates and cleans SAT results data, designing a minimal PostgreSQL schema and providing scripts for safe, repeatable data loading.

- **database_queries/**
Runs SQL queries from Python to analyze school patterns (boroughs, demographics, safety) and produces reproducible notebooks with queries, results, and insights.

- **incident_analysis/** 
Rapidly explores NYC school incident data in Google Sheets, answering core questions and identifying data quality issues.

- **school_directory_exploration/** 
Uses Python and Pandas to explore the NYC High School Directory, performing cleaning, summarization, and visualization in a well-documented notebook.

---

## 🧑‍💻 Environment & Setup
- Python 3.10+ (3.11 recommended)
- PostgreSQL 13+ (for database tasks)
- Jupyter Notebook
- packages: pandas, numpy, matplotlib, SQLAlchemy, psycopg2, python-dotenv, jupyter

Quick setup:
```
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

## ▶️ How to Run
1. Clone the repository and set up your Python environment.
2. For database tasks, configure your .env file with PostgreSQL credentials.
3. Open Jupyter Notebook in the repo root.
4. Explore each subfolder for notebooks and scripts.
5. Follow the checklists in each subproject’s README for step-by-step instructions.

## 📊 Insights & Deliverables
- Cleaned and normalized SAT and school directory data.
- SQL and Python-based analyses of school demographics, safety, and performance.
- Visualizations and summary insights for key questions.
- Google Sheets exploration of incident data with shared findings.

## 📎 Resources
- Example data files and templates in each subfolder.
- Notebooks and scripts are designed to be re-runnable and reproducible.
- See each subproject’s README for detailed instructions and links.
 
---

##  ⏭️ Next steps
1. **Advanced Data Visualization**
- Create interactive dashboards using Plotly, Dash, or Streamlit.
- Add geospatial visualizations (e.g., mapping schools/incidents by location).

2. **Machine Learning & Predictive Analysis**
- Build models to predict SAT scores or incident rates based on demographics.
- Cluster schools by performance, safety, or other features.

3. **Data Enrichment**
- Integrate additional datasets (e.g., attendance, graduation rates, funding).
- Cross-reference with external sources like NYC Open Data or census data.

4. **Automated Data Pipelines**
- Use Airflow or Prefect to automate data cleaning, loading, and analysis.
- Schedule regular updates and reporting.

5. **Web Application**
- Develop a simple web app for users to explore school data and insights.
- Allow filtering, searching, and custom visualizations.

6. **Web Application**
- Develop a simple web app for users to explore school data and insights.
- Allow filtering, searching, and custom visualizations.

7. **Collaboration & Open Source**
- Invite contributions from others (add a CONTRIBUTING.md).
- Package your analysis as a reusable template or toolkit.

---

## 📄 License
MIT

---

## 👤 Author

Hakim Murphy
