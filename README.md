# UrbanCart Big Data Analytics & Insights Pipeline

## Overview
End-to-end analytics pipeline for UrbanCart, a mid-size online retailer. Transforms raw
transactional, CRM, and supplier data into executive-ready business intelligence covering
customer segmentation, revenue forecasting, inventory risk, and product recommendations.

## Project Structure
```
urbancart_project/
├── data/
│   ├── raw/                  # ecommerce.db, legacy_customers_export.csv, product_catalog_2024.csv
│   └── processed/            # Cleaned Parquet/CSV + figures/
├── src/
│   ├── __init__.py
│   ├── sql_extraction.py     # Phase 1: 10 SQL queries → DataFrames
│   ├── data_cleaning.py      # Phase 2: Full cleaning pipeline
│   ├── numpy_analytics.py    # Phase 3: RFM, cosine similarity, regression, Monte Carlo
│   └── visualizations.py     # Phase 4: 8 strategic business charts
├── queries.sql               # Standalone SQL query library
├── analysis.ipynb            # Master annotated notebook (Phases 1–4)
├── main.py                   # Single-command pipeline entry point
├── generate_data.py          # Synthetic dataset generator
├── report.pdf                # Full analytical report (30+ pages)
├── executive_summary.pdf     # 1-page C-suite summary
└── README.md                 # This file
```

## How to Run

### Prerequisites
```
pip install --user pandas numpy matplotlib seaborn pyarrow reportlab openpyxl
```

### Step 1 — Generate Raw Data (first time only)
```
python generate_data.py
```
Generates `ecommerce.db`, `legacy_customers_export.csv`, and `product_catalog_2024.csv`
in `data/raw/`.

### Step 2 — Run Full Pipeline
```
python main.py --skip-data-gen
```
Executes all 5 phases end-to-end in ~45 seconds. Outputs:
- Cleaned datasets in `data/processed/`
- 9 figures in `data/processed/figures/`
- Console summary of all findings

### Step 3 — Regenerate PDFs and Notebook
```
python create_reports.py
python create_notebook.py
```

### Step 4 — Open Notebook (requires Jupyter)
```
jupyter notebook analysis.ipynb
```

## Phases Summary
| Phase | Description | Key Output |
|-------|-------------|------------|
| 1 | SQL Extraction | 10 query results as DataFrames |
| 2 | Data Cleaning | 9 cleaned datasets in data/processed/ |
| 3 | NumPy Analytics | RFM scores, recommendations, regression, Monte Carlo |
| 4 | Visualizations | 9 publication-quality charts |
| 5 | Pipeline | main.py single-command execution |

## Key Findings
- **Champions segment** (243 customers) drives ~28% of revenue
- **Mobile conversion gap**: desktop converts 2x faster — major UX opportunity
- **Books**: highest gross margin %; underrepresented in catalogue
- **Data quality**: 130 duplicate order rows (0.8%) inflated revenue reporting
- **Inventory**: ROP recommendations set for 3 critical products via Monte Carlo

## Team Contributions
| Member | Phases | Responsibilities |
|--------|--------|-----------------|
| Data Engineer | 1, 5 | SQL queries, pipeline architecture, main.py |
| Analytics Engineer | 2 | Data cleaning, entity resolution, outlier detection |
| Data Scientist | 3 | RFM, cosine similarity, regression, Monte Carlo (NumPy) |
| Analyst / Visualisation | 4 | 8 strategic charts, business narrative |
| Report Author | 6 | report.pdf, executive_summary.pdf, README |

---
*UrbanCart Analytics Pipeline | Big Data Term Project | 2025*
