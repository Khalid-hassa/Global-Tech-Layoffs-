# Global Tech Layoffs Analysis Dashboard

[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811.svg)](https://app.powerbi.com/view?r=eyJrIjoiMDY4OGE4MDMtZDdiZC00NWFkLTk0YzgtMDUxZWRkNTQ2NmRlIiwidCI6IjA0MzhhZTg4LWY4OTgtNDEyZS1hNDQ2LWM3Y2ZjY2E5Zjk0MSJ9)
[![Dataset](https://img.shields.io/badge/Dataset-2020--2025-blue.svg)](#dataset)

A business intelligence dashboard that analyzes global technology-industry layoffs from 2020 to 2025. Built in Microsoft Power BI, the project transforms workforce reduction data into an interactive reporting experience for studying layoffs by year, industry, country, company, and market share.

**[View the live dashboard](https://app.powerbi.com/view?r=eyJrIjoiMDY4OGE4MDMtZDdiZC00NWFkLTk0YzgtMDUxZWRkNTQ2NmRlIiwidCI6IjA0MzhhZTg4LWY4OTgtNDEyZS1hNDQ2LWM3Y2ZjY2E5Zjk0MSJ9)**

## Table of Contents

- [Project Overview](#project-overview)
- [Dashboard Preview](#dashboard-preview)
- [Key Findings](#key-findings)
- [Analysis Dimensions](#analysis-dimensions)
- [Dashboard Pages](#dashboard-pages)
- [Technology and Skills](#technology-and-skills)
- [Dataset](#dataset)
- [Getting Started](#getting-started)
- [How to Use](#how-to-use)
- [Conclusion](#conclusion)
- [Future Improvements](#future-improvements)
- [Author](#author)

## Project Overview

Technology-sector layoffs affect companies, employees, markets, and regional economies. This project provides a consolidated analytical view of layoffs worldwide, helping users identify:

- Annual layoff trends
- Industries with the largest workforce reductions
- Companies and countries most affected
- Monthly patterns across the reporting period
- Relative industry market share
- Detailed company-level and country-level data

The dashboard is designed for executive overview, exploratory analysis, and drill-through reporting.

## Dashboard Preview

### Overview

<img width="1362" height="692" alt="Power BI overview dashboard" src="https://github.com/user-attachments/assets/821fc2d6-d4e4-4807-b520-798474e46237" />

The overview page provides high-level KPIs and an interactive summary of layoffs by year and industry.

### Country and Company Analysis

<img width="1366" height="692" alt="Country and company analysis dashboard" src="https://github.com/user-attachments/assets/7aacbb39-54f0-4e42-8fb5-ffff7bfb4202" />

The country and company page compares the largest affected organizations and locations.

## Key Findings

| KPI | Value |
|---|---:|
| Reporting period | 2020–2025 |
| Employees laid off | 761,204 |
| Companies impacted | 2,805 |
| Countries affected | 67 |

Additional findings include:

- The Hardware industry recorded the largest industry share at **11.37%**, with **86,528 employees** laid off.
- The January-to-April period experienced the highest concentration of layoffs.
- **Intel** recorded more than **43,000** layoffs, the highest company-level total in the dataset.
- The **United States** was the most affected country, with more than **543,000** layoffs.
- **China** reported the lowest displayed country total at approximately **8,000** employees.
- **2023** was the peak year, with more than **264,000 layoffs**, representing approximately **31%** of the total.
- **2021** recorded the lowest annual total, at approximately **16,000 layoffs**.

> Findings should be interpreted within the limits of the source dataset and reporting period.

## Analysis Dimensions

The dashboard analyzes layoffs across:

- Year
- Month
- Industry
- Company
- Country
- Employee count
- Industry market share
- Percentage change over time

## Dashboard Pages

### 1. Overview

The overview page includes:

- Layoff KPI cards
- Year-wise layoff trend
- Layoff count and percentage visualizations
- Industry-level data bars
- Industry and year slicers
- A clear-filter action
- Page navigation controls

### 2. Country and Company Analysis

The country and company page includes:

- Top 10 companies by layoffs
- Top 10 countries by layoffs
- Stacked bar charts for comparison
- Year-wise layoff totals and trends
- Percentage-based trend analysis

### 3. Detailed View

The detailed view uses table and drill-through functionality to display supporting company- and country-level records.

## Technology and Skills

- Microsoft Power BI
- Interactive dashboard design
- Data modeling
- DAX or calculated measures
- Slicers and cross-filtering
- Conditional formatting
- KPI cards
- Stacked and line charts
- Drill-through navigation
- Business storytelling

## Dataset

The source dataset contains real-world or public layoff records spanning **2020 through 2025**. It includes workforce reduction information for technology companies across countries and industries.

Core analytical fields include:

| Field | Purpose |
|---|---|
| Company | Organization that announced layoffs |
| Industry | Business sector associated with the company |
| Country | Location affected by the reduction |
| Year | Reporting year |
| Month | Reporting month |
| Employees Laid Off | Number of employees impacted |

The source dataset is used solely for analytical reporting and portfolio demonstration.

## Getting Started

### Prerequisites

- Microsoft Power BI Desktop
- Access to the Power BI data source or dataset used when the report was created

### Open the Project

1. Download or clone this repository.
2. Open the Power BI report file in Microsoft Power BI Desktop.
3. Refresh the data source if credentials or file paths are required.
4. Use the overview, country/company, and detailed pages to explore the dataset.

```bash
git clone https://github.com/Khalid-hassa/Global-Tech-Layoffs-.git
cd Global-Tech-Layoffs-
```

## How to Use

1. Start on the **Overview** page.
2. Use the industry and year slicers to filter the report.
3. Compare total layoffs and industry share across the KPI and chart views.
4. Navigate to **Country & Company** for location and organization analysis.
5. Drill through from relevant visuals to inspect detailed records.
6. Use the clear-filter control to reset the dashboard view.

## Conclusion

The dashboard reveals that global technology layoffs peaked in 2023 and were concentrated across a limited set of industries, companies, and countries. Hardware companies represented the largest industry share in the reporting period, while the United States accounted for most recorded layoffs.

This project demonstrates practical skills in data visualization, dashboard navigation, comparative analysis, KPI reporting, and converting complex workforce data into accessible business insights.

## Future Improvements

- Add an explicit source and data update date
- Include additional published report links
- Add a data dictionary and refresh instructions
- Include sector-level population or workforce context for stronger normalization
- Add year-over-year percentage-change measures
- Add forecast and trend analysis
- Add automated data quality and refresh monitoring
- Publish an accessible mobile Power BI layout

## Author

**Khalid Hassan**

- GitHub: [@Khalid-hassa](https://github.com/Khalid-hassa)
