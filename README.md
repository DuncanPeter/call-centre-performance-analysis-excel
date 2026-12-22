# Call Centre Performance Analysis – Excel Project

## Project Overview

This project analyses **32,941 customer service calls** recorded during October 2020. The objective was to evaluate call centre performance, understand customer sentiment, examine customer satisfaction and identify patterns in customer interactions.

The analysis was conducted using Microsoft Excel, with data cleaning, PivotTables, calculated metrics, charts and a consolidated performance dashboard.

## Dashboard Preview

![Call Centre Performance Dashboard](./call-centre-dashboard.png.png)

## Tools and Techniques

- **Microsoft Excel**
- Data cleaning and validation
- PivotTables and PivotCharts
- Excel formulas and calculated metrics
- Data visualization
- KPI development
- Business insights and reporting

## Dataset Overview

- Reporting period: October 2020
- Total records: 32,941
- Original data columns: 12
- Additional analytical helper columns: 3

The dataset includes customer sentiment, CSAT scores, call timestamps, contact reasons, locations, communication channels, response-time categories and call durations.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Calls | 32,941 |
| Negative Sentiment | 51.88% |
| Positive Sentiment | 21.55% |
| Within SLA | 62.61% |
| Average CSAT | 5.55/10 |
| CSAT Response Coverage | 37.25% |

## Key Business Findings

1. **Customer Sentiment:** Negative and Very Negative sentiment accounted for 51.88% of calls, compared with 21.55% for Positive and Very Positive sentiment.

2. **Customer Satisfaction:** The average CSAT score was 5.55 out of 10. However, only 37.25% of calls had recorded satisfaction scores.

3. **Response-Time Performance:** 62.61% of calls were classified as Within SLA. Further clarification of the other response-time categories is needed before interpreting them as service failures.

4. **Call Reasons:** Billing questions accounted for 71.22% of all customer calls, making them the dominant reason for customer contact.

5. **Daily Call Volume:** Most days recorded approximately 1,045–1,170 calls, while October 31 recorded only one call. This unusual observation requires further investigation.

## Analysis and Visualizations

The dashboard presents six visualizations:

- Customer Sentiment Distribution
- Call Volume by Reason
- Call Response Time Performance
- Daily Call Volume – October 2020
- Average Customer Satisfaction by Sentiment
- Top Cities by Call Volume – October 2020

## Data Quality and Limitations

- No duplicate records were identified during data validation.
- CSAT scores contained 20,670 missing values.
- Missing CSAT values were not replaced with zero or artificially estimated.
- Response-time category definitions were not sufficiently clear to establish the meaning of Above SLA and Below SLA.
- October 31 recorded only one call, an observation that may affect daily averages and requires investigation.
- The dataset covers only one month, so longer-term performance trends cannot be established.

## Project Deliverables

- `call center.xlsx` – Excel workbook containing the analysis and dashboard.
- `Call Center.xlsx.pdf` – PDF version of the dashboard.
- `call-centre-dashboard.png` – Dashboard preview image.

## Conclusion

This project demonstrates practical Excel data analysis skills, including data preparation, exploratory analysis, KPI development, PivotTables, visualization and business reporting.

The findings highlight customer dissatisfaction, billing-related contact demand and gaps in customer satisfaction data, providing useful areas for further investigation and operational improvement.
