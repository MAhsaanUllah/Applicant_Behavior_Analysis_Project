# Applicant Behavior Analysis 📊

[![Python](https://img.shields.io/badge/Python-3.12-blue)](https://www.python.org/)
[![Colab](https://img.shields.io/badge/Google%20Colab-Notebook-orange)](https://colab.research.google.com/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Analytics](https://img.shields.io/badge/Analytics-EDA-red)](https://en.wikipedia.org/wiki/Exploratory_data_analysis)

---

## Overview
This project provides a **comprehensive analysis of applicant behavior** on Internee.pk, focusing on:

- Traffic sources driving applicants.
- Engagement metrics and trends.
- Conversion rates and bottleneck identification.
- Actionable insights and recommendations to optimize marketing strategies and user conversion.

The analysis includes raw and cleaned datasets, visualizations, and a professional PDF report summarizing key findings.

---

## 🚀 Project Workflow

### Phase 1 – Data Collection
- Gathered raw web analytics data.
- Ensured data completeness and integrity.

### Phase 2 – Data Cleaning & Preprocessing
- Removed duplicates and handled missing values.
- Standardized numeric and object columns.
- Cleaned and renamed columns for consistency.

### Phase 3 – Exploratory Data Analysis (EDA)
- Visualized top traffic sources, engagement, and conversion.
- Identified trends and anomalies in applicant behavior.
- Generated histograms, scatterplots, boxplots, and heatmaps.

### Phase 4 – Conversion & Bottleneck Analysis
- **Step 1:** Top Applicant Sources – identify high-traffic sources.  
- **Step 2:** Conversion Rate by Source – calculate which sources lead to applications.  
- **Step 3:** User Engagement & Metrics – analyze sessions, pageviews, revenue, and transactions.  
- **Step 4:** Identify Bottlenecks – detect sources with low conversion or engagement.

### Phase 5 – Applicant Behavior Insights
- Detect drop-offs and highlight high-traffic but low-converting sources.
- Provide actionable insights based on behavioral patterns.

### Phase 6 – Insights & Recommendations
**Key Insights:**  
- High-converting sources and low-engagement sources.  
- Monthly trends in sessions, conversions, and engagement.  

**Recommendations:**  
- Focus on high-converting sources.  
- Optimize UX and reduce friction for low-converting sources.  
- Retarget early drop-offs.  
- Improve underperforming campaigns or months.

---

## 📂 Project Structure

# Applicant_Behavior_Analysis_Project

## Folder Structure

- **data/**
  - **raw/** – Original CSV/Excel datasets
  - **processed/** – Cleaned datasets

- **notebooks/**
  - `Applicant_Behavior_Analysis.ipynb` – Main analysis notebook

- **visuals/** – Charts, plots, and visualizations
  - `top_sources_conversion_rate.png`
  - `engagement_vs_conversion.png`
  - ...

- **report/**
  - `Applicant_Behavior_Analysis_Report.pdf` – Final PDF report



---

## 🛠 Tools & Technologies
- **Python Libraries:** Pandas, NumPy, Matplotlib, Seaborn, FPDF  
- **Environment:** Google Colab  
- **Visualization & Reporting:** PNG charts, PDF report  
- **Version Control:** GitHub  

---

## 💻 How to Use
1. Clone this repository.
2. Upload your raw dataset to `data/raw/`.
3. Open `Applicant_Behavior_Analysis.ipynb` in Google Colab.
4. Run each cell sequentially to:
   - Clean and preprocess data
   - Generate visualizations
   - Create the PDF report
5. Download outputs:
   - `data/processed/` → cleaned datasets  
   - `visuals/` → PNG charts  
   - `report/` → PDF report  

---

## 📊 Deliverables
- Cleaned dataset (`CSV`)
- Multiple visualizations (`PNG`) including:
  - Top traffic sources
  - Engagement distribution
  - Conversion rate analysis
  - Applicant behavior dashboard
  - Feature correlation heatmap
- Professional PDF report with all visuals and insights

---

## License
This project is licensed under the **MIT License**.  
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

