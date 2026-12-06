
# SWYNEX Task 04 – Retail Profitability Analysis

## Project Overview
This project analyzes a synthetic retail transaction dataset
to identify and rank three margin improvement opportunities.

## Dataset
- Original records: 525
- Exact duplicates removed: 25
- Quarantined records: 17
- Final cleaned records: 483
- Analysis period: January–May 2026

## Tools Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- PowerPoint (python-pptx)

## Key Business KPIs
| KPI | Result |
|---|---:|
| Total Sales | Rs. 754,970.00 |
| Total Cost | Rs. 489,739.93 |
| Gross Profit | Rs. 265,230.07 |
| Gross Profit Margin | 35.13% |
| Returned Orders | 39 |
| Return Rate | 8.07% |

## Ranked Recommendations
1. South Region – Estimated uplift: Rs. 2,803.27
2. March – Estimated uplift: Rs. 2,684.95
3. Office Category – Estimated uplift: Rs. 1,769.60

All impacts are illustrative scenario estimates based on
constant sales value and stated margin assumptions.
They are not guaranteed results. Scenarios may overlap.

## Validation
Three validation cases were executed:
- TC01: Normal valid dataset – PASS
- TC02: Empty dataset – PASS
- TC03: Invalid returned value – PASS

See validation_results.csv for expected and observed results.

## Project Files
- cleaned_retail_sales.csv
- quarantined_records.csv
- category_profitability.csv
- region_profitability.csv
- monthly_profitability.csv
- ranked_margin_recommendations.csv
- decision_memo.md
- SWYNEX_Task_04_Retail_Profitability_Presentation.pptx
- validation_results.csv

## Reproducibility
1. Open the notebook in Google Colab.
2. Upload the original retail-sales-raw.csv file.
3. Upload the data-dictionary.csv file.
4. Run the notebook cells in sequence.
5. Review generated files in the output folder.

## Assumptions and Limitations
- The dataset is synthetic and intended for practice.
- Scenario estimates assume sales value remains constant.
- Real-world demand, supplier negotiations and operational
  constraints were not modeled.
- The three scenarios are calculated independently.
- Results should be validated against real business data
  before any implementation.

## Data Integrity
The original input dataset was preserved separately.
Cleaned and quarantined records were exported as separate files.
No real customer information or confidential production data
was used.
