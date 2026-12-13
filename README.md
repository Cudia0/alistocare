<p align="center">
  <img src="04_Dashboard/alistoCare-logo.svg" width="220" alt="AlistoCare logo">
</p>

# AlistoCare

**Health Center Queue Companion — Patient Flow and Wait Time Analytics**

**BUSANALY: Business Analytics — Final Project**  
**Group:** AlistoCare Analytics Team  
**Status:** ✅ Completed — all deliverables finished  
**Live dashboard:** https://alistocare.onrender.com/  
**Repository:** https://github.com/Cudia0/alistocare

---

## Project Overview

AlistoCare is a proposed digital queue management system for community health centers. This project analyzes real patient flow data to understand wait time patterns, identify high-demand departments and time periods, and inform the design and pilot planning of AlistoCare.

**Dataset:** Healthcare Analytics Patient Flow Data (Kaggle, CC0 Public Domain)  
**Records:** 9,216 patient encounters | **Period:** January 4, 2023 – December 10, 2024  
**Privacy:** PII anonymized per Data Privacy Act of 2012 (RA 10173) — SSN-format IDs pseudonymized, name column dropped

---

## Key Findings (Real Data)

| Metric | Value |
|--------|-------|
| Total patient encounters | 9,216 |
| Average wait time | 35.26 minutes |
| Median wait time | 35.00 minutes |
| Admission rate | 50.0% |
| Patients waiting > 30 min | 59.3% |
| Peak wait hour | 3:00 AM (37.2 min avg) |
| Correlation: wait time vs satisfaction | -0.021 (negligible) |

---

## Repository Structure

```
alistocare/
├── 01_GroupRegistration/        BUSANALY group registration (PDF)
├── 02_ProjectProposal/          Project proposal documents
├── 03_Analysis Files/           Analysis deliverables (BUSANALY Deliverable #4)
├── 04_Dashboard/                Interactive HTML dashboard (HTML/CSS/JS)
├── 05_Documentation-BusinessReport/  Final business report (DOCX + PDF)
├── 06_Presentation_PeerReviewReports/ Management presentation + peer review results
├── data/                        Source datasets
├── documentation/               Methodology, data dictionary, QA reports
├── guide_files/                 BUSANALY guidelines and sample report
└── penpot_files/                Penpot design files (alistocare.penpot)
```

---

## Documentation Navigation

All Markdown files in this project are cross-linked below for easy navigation:

### 📋 Project Proposal
- [Project Proposal — AlistoCare (BUSANALY format)](02_ProjectProposal/Project_Proposal_AlistoCare.md)

### 📊 03_Analysis Files (Analysis Deliverables)
- [README — Analysis Folder Overview](03_Analysis%20Files/README.md)

### 📖 Documentation
- [README — Project Overview](documentation/README.md)
- [Data Dictionary — Field Definitions](documentation/Data_Dictionary.md)
- [Analysis Methodology — Questions, KPIs, Cleaning](documentation/Analysis_Methodology.md)
- [Data Quality Report — Validation & Acceptance Gate](documentation/Data_Quality_Report.md)
- [Analysis QA Report — Package Testing](documentation/Analysis_QA_Report.md)

### 🖥️ 04_Dashboard (Interactive Dashboard)
- [Dashboard HTML](04_Dashboard/index.html) — Interactive HTML dashboard with KPI cards and charts
- [Dashboard CSS](04_Dashboard/style.css) — Stylesheet
- [Dashboard JS](04_Dashboard/app.js) — Chart rendering and interactivity
- Live version: https://alistocare.onrender.com/

### 📄 05_Documentation-BusinessReport (Business Report)
- [Grp5_AlistoCare.docx](05_Documentation-BusinessReport/Grp5_AlistoCare.docx) — Final business report
- [Grp5_AlistoCare.pdf](05_Documentation-BusinessReport/Grp5_AlistoCare.pdf) — PDF export

### 🎤 06_Presentation_PeerReviewReports (Presentation + Peer Review)
- [Grp5_AlistoCare.pptx](06_Presentation_PeerReviewReports/Grp5_AlistoCare.pptx) — Management presentation
- [Grp5_AlistoCare.pdf](06_Presentation_PeerReviewReports/Grp5_AlistoCare.pdf) — PDF export
- [Grp5_PR_Results_AlistoCare.pdf](06_Presentation_PeerReviewReports/Grp5_PR_Results_AlistoCare.pdf) — Peer review results

### 🎨 Penpot Design Files
- [alistocare.penpot](penpot_files/alistocare.penpot) — Penpot design file for the dashboard UI
- [alistocare_penpot.pdf](penpot_files/alistocare_penpot.pdf) — Exported Penpot dashboard (PDF)
- Original Kaggle dataset: `data/healthcare_analytics_patient_flow_data.csv`
- Anonymized dataset: `03_Analysis Files/healthcare_analytics_anonymized.csv`
- Cleaned dataset: `03_Analysis Files/healthcare_analytics_cleaned.csv`

---

## BUSANALY Deliverables Status

✅ **All deliverables completed.**

| Deliverable | Due | Status |
|-------------|-----|--------|
| Group Registration | Oct 22, 2026 | ✅ Completed |
| Project Proposal | Oct 22, 2026 | ✅ Completed |
| Progress Check | Oct 27, 2026 | ✅ Completed |
| Analysis Files | Nov 3, 2026 | ✅ Completed (Colab tested) |
| Dashboard | Nov 10, 2026 | ✅ Completed (HTML/CSS/JS + Penpot design, live at https://alistocare.onrender.com/) |
| Business Report | — | ✅ Completed (`05_Documentation-BusinessReport/Grp5_AlistoCare.docx` + PDF) |
| Management Presentation | — | ✅ Completed (`06_Presentation_PeerReviewReports/Grp5_AlistoCare.pptx` + PDF) |
| Peer Review Reports | — | ✅ Completed (`06_Presentation_PeerReviewReports/Grp5_PR_Results_AlistoCare.docx` + PDF) |

## Code Compatibility

- **`AlistoCare_Dashboard.py`** — Dashboard builder (Colab compatible)
- **`AlistoCare_Dashboard.xlsx`** — Interactive Excel dashboard
- **`AlistoCare_Transform.py`** — Data transformation (original → anonymized → cleaned), Google Colab compatible
- **`AlistoCare_Analysis.py`** — Analysis script, Google Colab compatible (file upload helper, no `__file__` dependency)
- **`AlistoCare.ipynb`** — Analysis notebook, Google Colab compatible (upload cell at setup)
- All scripts tested end-to-end in Colab: 9,216 rows loaded, all validation checks PASS, all analytics execute without errors

---

## Requirements Compliance

- ✅ Real business data from credible public source (Kaggle CC0)
- ✅ Minimum 1,000 rows (9,216 actual)
- ✅ Minimum 8 variables (10 core, 19 with derived fields)
- ✅ Documented source with URL and retrieval date
- ✅ PII anonymized per RA 10173
- ✅ Descriptive, diagnostic, predictive, and prescriptive analysis covered
- ✅ Reproducible code (Python script + Jupyter notebook + Excel workbook)
- ✅ No fabricated data or results

---

## Project Completion

All BUSANALY final-project deliverables are finished:

1. ✅ Group registration — `01_GroupRegistration/BUSANALY_Group-Registration.pdf`
2. ✅ Project proposal — `02_ProjectProposal/` (Markdown + PDF)
3. ✅ Analysis files — `03_Analysis Files/` (transform, analysis script + notebook, workbooks; Colab tested)
4. ✅ Interactive dashboard — `04_Dashboard/` (HTML/CSS/JS, live at https://alistocare.onrender.com/)
5. ✅ Business report — `05_Documentation-BusinessReport/Grp5_AlistoCare.docx` + PDF export
6. ✅ Management presentation — `06_Presentation_PeerReviewReports/Grp5_AlistoCare.pptx` + PDF export
7. ✅ Peer review results — `06_Presentation_PeerReviewReports/Grp5_PR_Results_AlistoCare.docx` + PDF export
8. ✅ Reports exported to PDF per naming convention: `BUSANALY_<Section>_<GroupName>_<Deliverable>`

---

**Maintained by:** AlistoCare Analytics Team  
**Last updated:** December 13, 2026
