# Visualizing Healthcare Access in Ireland
## A Data-Driven Analysis of Hospital Waiting Time Trends

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Healthcare Analytics](https://img.shields.io/badge/Domain-Healthcare%20Analytics-blue)
![Data Analysis](https://img.shields.io/badge/Focus-Data%20Analysis-green)
![Period](https://img.shields.io/badge/Study%20Period-2022--2026-purple)

## Project Overview

This project presents a data-driven analysis of public hospital waiting list trends in Ireland from 2022 to 2026 using Microsoft Power BI.

The analysis focuses on two major healthcare service categories:

- **Outpatient (OP):** Patients waiting for outpatient consultations.
- **Inpatient/Day-Case (IPDC):** Patients waiting for hospital admission and scheduled procedures.

The project transforms publicly available National Treatment Purchase Fund (NTPF) waiting list datasets into interactive visual dashboards to examine waiting list volumes, waiting time categories, hospital-level differences and trends over time.

## Research Question

What trends can be identified in Irish public hospital outpatient and inpatient/day-case waiting lists from 2022 to 2026, and how can interactive visualization contribute to analysing healthcare access?

## Project Objectives

- Analyse outpatient and inpatient/day-case hospital waiting list data.
- Examine waiting list trends across the available reporting periods.
- Compare waiting list volumes across hospitals.
- Investigate differences between adult and children waiting lists.
- Analyse the distribution of patients across waiting time categories.
- Develop interactive Power BI dashboards to support healthcare data interpretation.

## Data Source

The datasets used in this project were obtained from the official National Treatment Purchase Fund (NTPF) Open Data portal.

**Source:** https://www.ntpf.ie/waiting-list-data/open-data/

The analysis uses annual outpatient and inpatient/day-case waiting list datasets covering 2022–2026.

Key data fields include:

- Reporting date
- Hospital name
- Adult/children category
- Waiting time categories
- Total number of patients waiting

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| NTPF Open Data | Healthcare waiting list data |
| GitHub | Project documentation and portfolio presentation |

## Data Preparation and Methodology

The datasets were prepared using Power Query in Microsoft Power BI.

The main preparation steps included:

1. Importing annual outpatient and inpatient/day-case datasets.
2. Organising outpatient and inpatient/day-case data separately.
3. Renaming queries for easier identification and management.
4. Identifying and removing blank rows.
5. Appending annual outpatient datasets from 2022 to 2026 into `OP FINAL APPEND`.
6. Appending annual inpatient/day-case datasets into `IP APPEND FINAL`.
7. Preparing reporting dates, hospital names, patient categories and waiting time categories for visualization.

This process created consolidated datasets suitable for time-based analysis and hospital-level comparisons.

## Dashboard Development

The project contains three Power BI dashboard pages.

### 1. Outpatient Waiting List Dashboard

This dashboard examines outpatient waiting list trends.

Key visualizations include:

- Total waiting patients KPI.
- Patients waiting 18 months or more.
- Hospital comparison chart.
- Waiting list trends over time.
- Adult versus children comparison.
- Waiting time category distribution.
- Reporting date slicer.

**Dashboard screenshot:**

![Outpatient Dashboard](screenshots/outpatient-dashboard.png)

### 2. Inpatient/Day-Case Waiting List Dashboard

This dashboard examines patients waiting for inpatient admission and day-case procedures.

Key visualizations include:

- Total waiting list KPI.
- Patients waiting 18 months or more.
- Hospital-level comparison.
- Waiting list trends over time.
- Adult versus children comparison.
- Waiting time category distribution.
- Reporting date slicer.

**Dashboard screenshot:**

![Inpatient Dashboard](screenshots/inpatient-dashboard.png)

### 3. National Comparison and Insights Dashboard

This dashboard brings together outpatient and inpatient/day-case analysis at the national level.

Key visualizations include:

- Outpatient and inpatient/day-case KPI comparison.
- Service-level waiting list comparison.
- Waiting time category comparison.
- Yearly waiting list trends.
- Patients waiting 18 months or more.
- Healthcare-related word cloud.
- Key findings and insights.

**Dashboard screenshot:**

![National Comparison Dashboard](screenshots/national-comparison-dashboard.png)

## Power BI Dashboard File

The complete interactive Power BI dashboard is available here:

[Download Power BI Dashboard](dashboard/ireland-healthcare-waiting-list-analysis.pbix)

Open the file using Microsoft Power BI Desktop to explore the dashboard.

## Waiting Time Categories

The analysis examines four waiting time categories:

| Category | Waiting Period |
|---|---|
| Category 1 | 0–6 months |
| Category 2 | 6–12 months |
| Category 3 | 12–18 months |
| Category 4 | 18 months or more |

## Key Areas of Analysis

- Comparison of outpatient and inpatient/day-case waiting lists.
- Hospital-level differences in waiting list volumes.
- Distribution of waiting patients across time categories.
- Differences between adult and children waiting lists.
- Changes in waiting list trends across available reporting dates.
- Identification of long waiting periods requiring further investigation.

## Healthcare Relevance

This project connects with the All-Ireland Nursing & Midwifery Digital Health Capability Framework, particularly:

- **Domain 3 – Data and Information Quality:** Emphasises data preparation, accuracy, integrity and management.
- **Domain 4 – Information-enabled Care:** Demonstrates how healthcare data can be transformed into information that supports analysis and informed discussion.
- **Domain 5 – Technology:** Highlights the use of digital tools such as Power BI for healthcare data analysis.

## Limitations

This analysis describes patterns in the available waiting list data. It does not establish the underlying causes of waiting list delays or demonstrate that any particular intervention improves patient outcomes. Further investigation would be required to understand these factors.

## Project Structure

```text
ireland-healthcare-waiting-list-analysis/
│
├── data/
│   └── README.md
│
├── dashboard/
│   └── README.md
│
├── screenshots/
│   ├── outpatient-dashboard.png
│   ├── inpatient-dashboard.png
│   └── national-comparison-dashboard.png
│
├── documentation/
│   └── README.md
│
├── README.md
└── LICENSE
```

## Skills Demonstrated

- Healthcare Data Analytics
- Microsoft Power BI
- Power Query
- Data Cleaning and Transformation
- Data Consolidation
- Interactive Dashboard Development
- Data Visualization
- Trend Analysis
- Comparative Analysis
- Healthcare Information Interpretation

## Conclusion

This project demonstrates how publicly available Irish hospital waiting list data can be organised, analysed and presented through interactive Power BI dashboards.

By examining outpatient and inpatient/day-case waiting list trends, hospital comparisons and waiting time categories, the project provides a visual perspective on healthcare access in Ireland.

---

**Project:** Visualizing Healthcare Access in Ireland – A Data-Driven Analysis of Hospital Waiting Time Trends.

**Data Source:** National Treatment Purchase Fund (NTPF), Ireland.

**Developed using:** Microsoft Power BI and Power Query.

## Download the Power BI Dashboard

The complete interactive Power BI dashboard is available below:

[Download the Power BI Dashboard (.pbix)](dashboard/ireland-healthcare-waiting-list-analysis.pbix)

Open the downloaded file using Microsoft Power BI Desktop.
