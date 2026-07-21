# CMS Hospital Value Analytics

An Excel-based healthcare analytics project that benchmarks U.S. hospitals across quality, patient outcomes, patient experience, and Medicare spending.

## Business question

Which U.S. hospitals provide strong quality and patient outcomes without unusually high Medicare spending?

## Project overview

Five public CMS hospital datasets were consolidated into one hospital-level analytical table using **Facility ID** as the common identifier. The project evaluates hospitals using five key performance indicators (KPIs):

| KPI | Preferred direction |
| --- | --- |
| Overall hospital rating | Higher |
| Mortality rate | Lower |
| Readmission rate | Lower |
| Patient rating of 9 or 10 | Higher |
| Medicare spending ratio | Lower, while maintaining quality |

## Dataset summary

| Metric | Result |
| --- | ---: |
| Hospitals in the cleaned dataset | 5,432 |
| Duplicate Facility IDs | 0 |
| Hospitals with all five KPI values | 2,588 |
| Complete-case coverage | 47.6% |
| Hospitals passing the high-value filters | 543 |

## Analytical workflow

1. Reviewed the project requirements and defined the business question.
2. Combined five CMS datasets at the hospital level using Facility ID.
3. Checked duplicate IDs, missing KPI values, and complete-case coverage.
4. Filtered complete-case hospitals using the following rules:
   - Overall rating of 4 or 5
   - Medicare spending ratio at or below 1.00
   - Mortality performance better than or no different from the national rate
   - Readmission performance better than or no different from the national rate
   - Patient rating at or above the dataset median of 69%
5. Ranked the remaining 543 hospitals across all five KPIs.
6. Averaged the five KPI ranks using equal weights to produce the final value rank.
7. Created an Excel dashboard, documented insights, and recorded limitations.

## Key findings

- **New England Baptist Hospital** ranked first under the selected filters and equal-weight model. It had a 5-out-of-5 overall rating, a 3.2% mortality rate, an 11.7% readmission rate, an 84% patient rating, and a 0.91 spending ratio.
- **St Johns Medical Center** had the lowest spending ratio among the Top 5 at 0.81, approximately 19% below the 1.00 benchmark. However, its 14.0% readmission rate was the highest among the Top 5, showing an important cost-outcome trade-off.
- Only **2,588 of 5,432 hospitals** had complete data for all five KPIs. The 47.6% complete-case coverage limits nationwide comparison.
- All five leading candidates had 5-out-of-5 overall ratings, patient ratings between 81% and 84%, and spending ratios below the 1.00 benchmark.

## Recommendations

- Use New England Baptist Hospital as a benchmark candidate for balancing patient experience, favorable readmission performance, and below-benchmark Medicare spending.
- Investigate the drivers of St Johns Medical Center's 14.0% readmission rate before treating its low spending ratio as evidence of overall high value.
- Improve KPI reporting and data collection because more than half of hospitals are missing at least one required measure.
- Validate the equal-weight ranking model with clinical and business stakeholders before using the results for operational decisions.

## Dashboard contents

The Excel dashboard includes:

- Top 5 high-value hospital table
- Total hospital, complete-case, coverage, and candidate-count KPIs
- Top 5 patient-rating comparison
- Hospital data-completeness chart
- Top 5 Medicare spending-ratio comparison
- Top 5 readmission-rate comparison

## Limitations

- Only 47.6% of hospitals had complete data for all five KPIs, so more than half of the original hospitals were excluded from the final ranking.
- Equal weighting is an analytical assumption and is not an official CMS clinical ranking method. Different KPI weights could change the results.
- The KPIs may cover different reporting periods.
- Hospital-level averages cannot explain why a hospital performed well or poorly and should not be interpreted as individual patient outcomes.
- The results identify strong candidates under the selected rules; they do not prove that one hospital is universally the best hospital in the United States.

## Project files

- [`CMS_Hospital_Value_Analytics_Project.xlsx`](CMS_Hospital_Value_Analytics_Project.xlsx) — final Excel analysis and dashboard
- [`DATA_SOURCES.md`](DATA_SOURCES.md) — official CMS data sources and download notes

## Skills demonstrated

- Requirements analysis and KPI definition
- Data cleaning and data-quality assessment
- Multi-file matching with a stable hospital identifier
- Excel formulas, filters, ranking, and dashboard design
- Healthcare benchmarking and business insight development
- Documentation of methodology, recommendations, and limitations

## Data source

Public hospital data from the [Centers for Medicare & Medicaid Services (CMS)](https://data.cms.gov/provider-data/).

> This portfolio project is for analytical learning and demonstration. It is not a clinical decision tool or an official CMS hospital ranking.
