# thyssenkrupp_steel_emissions_review
Emissions and waste review carried out using Power Query, Excel and an interactive dashboard in Tableau(based on public EU data, Not affiliated with any companies)
# Emissions and waste review: thyssenkrupp Steel Europe
Independent portfolio project based on public EU data. Not affiliated with thyssenkrupp or any other companies.

**[Open the interactive dashboard](https://public.tableau.com/app/profile/aiswarya.kuniyil/viz/thyssenkruppSteelemissionsreview2017-2024/Dashboard)** | **[Read the 2-page report](04_report/management_report.pdf)** | **[Detailed report](04_report/project_report.pdf)**

![Dashboard](03_dashboard/dashboard.png)

## Question
How much do the company's sites emit, and which sites matter most?

## Key results
- Reported direct CO2 was 15.17 million tonnes in 2024, which is 11% less than the 2017 value.
- Four sites in Duisburg(Germany) cause 83% of it. Two of them are power plants.
- Waste sent for disposal more than doubled in one year, from 91 to 188 thousand tonnes.
- One CO2 value from 2016 does not match the fuel used, so the trend starts in 2017.

## What I did
| Step | Tool |
| --- | --- |
| Filtered and cleaned the data from 3 files and combined them into one table | Power Query |
| Decided which of 34 site records belong to the company | Excel |
| Calculated KPIs and compared with three competitors | Excel |
| Checked unusual values against fuel data | Excel |
| Built and published a dashboard | Tableau Public |
| Wrote the review report | Overleaf |

## Limits
- Sites only report values above legal thresholds, so the total is probably slightly too low.
- This is not a full carbon footprint. Scope 2, Scope 3 and production volumes are not included.

## Data
European Environment Agency, Industrial Reporting, version of 15 December 2025, accessed through [Kaggle](https://www.kaggle.com/datasets/lapnguyen344/e-prtr-jeapm). The original files are too large for this repository. 

I used an AI assistant for the selection of project topic and planning. I worked through the analysis and checked the results myself.
