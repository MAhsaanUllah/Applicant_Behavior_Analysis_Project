# Applicant Behavior Analysis

## Overview
This project analyzes applicant behavior on Internee.pk (or your platform), focusing on traffic sources, engagement metrics, conversion trends, and bottleneck identification. The goal is to provide actionable insights to optimize marketing efforts and improve applicant conversion.

## Project Phases

### Phase 1 – Data Collection
- Collected raw web analytics data.
- Verified data integrity and completeness.

### Phase 2 – Data Cleaning & Preprocessing
- Removed duplicates and handled missing values.
- Converted relevant columns to numeric types.
- Standardized column names for consistency.

### Phase 3 – Exploratory Data Analysis (EDA)
- Analyzed top traffic sources by sessions, pageviews, and revenue.
- Visualized engagement metrics and conversion trends.
- Identified patterns and anomalies in user behavior.

### Phase 4 – Conversion & Bottleneck Analysis
- **Step 1:** Top Applicant Sources  
  Analyzed which Source / Medium brings the most applicants.  
- **Step 2:** Conversion Rate by Source  
  Identified sources leading to actual applications.  
- **Step 3:** Analyze User Engagement & Metrics  
  Evaluated Sessions, Pageviews, Revenue, and Transactions.  
- **Step 4:** Identify Bottlenecks & Optimize Conversion  
  Detected where applicants drop off and which sources underperform.

### Phase 5 – Applicant Behavior Insights
- Objective: Identify patterns in applicant behavior, detect drop-offs, and highlight sources with high traffic but low conversions.

### Phase 6 – Insights & Recommendations
- **Key Insights:**  
  - Sources with the highest conversion rate.  
  - Sources with the highest bounce rate or low engagement.  
  - Monthly trends in sessions, engagement, and conversion.
- **Recommendations:**  
  - Focus marketing efforts on high-converting sources.  
  - Improve UX or reduce friction for low-converting sources.  
  - Retarget users dropping off early or with low engagement.  
  - Optimize underperforming months or campaigns.

## Data & Files Structure

Applicant_Behavior_Analysis_Project/
│
├── data/
│ ├── raw/ # Original datasets (CSV/Excel)
│ └── processed/ # Cleaned/processed datasets
│
├── notebooks/
│ └── Applicant_Behavior_Analysis.ipynb
│
├── visuals/ # Charts, plots, and visualizations
│ ├── top_sources_conversion_rate.png
│ ├── engagement_vs_conversion.png
│ └── ...
│
├── report/
│ └── Applicant_Behavior_Analysis_Report.pdf



## Tools & Technologies
- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Google Colab
- FPDF for PDF report generation
- GitHub for version control

## How to Run
1. Clone the repository.
2. Upload the raw dataset to `data/raw/`.
3. Open `Applicant_Behavior_Analysis.ipynb` in Colab.
4. Run each cell sequentially to clean data, generate visuals, and create the PDF report.
5. Download cleaned datasets, PNG charts, and the PDF report from their respective folders.

## License
[MIT License](LICENSE)
