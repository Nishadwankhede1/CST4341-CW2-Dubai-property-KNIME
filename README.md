# Dubai property market after the 2026 regional shock (KNIME)

Coursework 2 for CST4341 Data Management for Business Intelligence (Middlesex University Dubai, 2026-27), by Nishad Wankhede.

The project asks one question: after the 2026 regional shock, where in Dubai is residential property still worth buying, and what is a fair price to pay for it? It uses 685,236 Dubai Land Department (DLD) transactions from January 2024 to 7 December 2026. All cleaning, modelling and clustering was done in KNIME Analytics Platform 5.12.

## Workflows

The three workflows are in `workflows/` as `.knwf` files. They were exported without data, so each one has to be executed after import.

| File | What it does |
|---|---|
| `CW2_DLD_Data_Preparation.knwf` | Reads the 2024-2025 history files and the 2026 file, removes duplicates, renames the 2026 columns, fills in 2026 area names through the project, keeps sales only, adds price per square metre and a war-period flag (from 28 February 2026), and removes extreme prices with a 1.5 × IQR rule per property type. Writes `dld_sales_clean.csv` (all types) and `dld_flats_model.csv` (413,771 flat sales). |
| `CW2_DLD_Modelling.knwf` | Splits flat sales by time (train January 2024 to June 2026, test July to December 2026), adds the median price of each project, and compares linear regression, random forest and gradient boosted trees. Also measures how far each test sale was from the model's fair price. |
| `CW2_DLD_Clustering.knwf` | Compares the same dates in 2025 and 2026 (28 February to 30 November), builds area features (price level, off-plan share, change in sales, change in price), groups 59 areas with k-means (k = 5), and holds the KNIME dashboard ("DLD Market and Model Dashboard", select it and press F10). |

## Data

The data is not in this repository because the files are too large for GitHub (up to 170 MB each). It is open data from the DLD and Dubai Data:

- https://dubailand.gov.ae/en/open-data/real-estate-data (Transactions)
- https://data.dubai/en/l/470061

The CSV Reader and CSV Writer nodes point to `C:\Users\nisha\Downloads\...`. After importing, change those paths to wherever you save the files. Run the workflows in this order: Data Preparation, then Modelling, then Clustering.

## Main results

| Model (test set July to December 2026) | R² | MAE (AED/sq m) | RMSE (AED/sq m) | MAPE |
|---|---|---|---|---|
| Baseline: project median only | 0.661 | 2,667 | 4,144 | 15.7% |
| Linear regression | 0.732 | 2,497 | 3,690 | 14.3% |
| Random forest | 0.792 | 2,081 | 3,246 | 11.5% |
| Gradient boosted trees | 0.806 | 2,021 | 3,138 | 10.7% |

- Sales from 28 February to 30 November 2026 were 33% below the same dates in 2025, while the median flat price per square metre from July to November was only 1% to 6% lower. Owners held their prices and the market adjusted through the number of deals.
- Compared with the gradient boosted trees fair price, the median test sale was 1.1% above it, and only one sale in ten was 13.2% or more below it. A flat offered at about 13% to 15% below the model's fair price is a good deal.
- K-means split 59 areas into five segments (mean silhouette 0.276). A test run of k = 2 to 8 is kept in the Clustering workflow: k = 2 scored higher (0.331) but only split cheaper ready areas from the rest, and k = 5 scored best of k = 3 to 8. The lower-priced ready communities kept their buyers best, for example International City (Al Warsan First and Warsan Fourth), Arjan (Al Barshaa South Third), Damac Hills and Mudon.

## Tools

KNIME Analytics Platform 5.12.1 (CSV Reader, Row Filter, Joiner, GroupBy, Rule Engine, Numeric Outliers, Linear Regression, Random Forest and Gradient Boosted Trees learners, k-Means, Silhouette Coefficient, Bar Chart, Line Plot and Table View).
