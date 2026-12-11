# RFM Customer Segmentation with K-Means

## Project Overview
This project segments retail customers using Recency, Frequency, and Monetary (RFM) analysis followed by K-Means clustering. The workflow builds customer-level RFM features from transaction data, evaluates candidate cluster counts, and profiles the resulting groups.

## Dataset
- **Source:** UCI Machine Learning Repository — [Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Original records:** 541,909 transactions
- **Original columns:** 8
- **Cleaned transactions:** 397,884
- **Customers analyzed:** 4,338

## Notebooks
- [Original IBM K-Means notebook](IBM_2_KMeans_CustomerClustering.ipynb)
- [Improved RFM Customer Segmentation notebook](RFM_Customer_Segmentation.ipynb)

The improved notebook covers dataset loading, transaction cleaning, RFM aggregation, log transformation, standardization, Elbow and Silhouette evaluation (K=2–8), K-Means clustering, cluster profiling, comparison charts, PCA visualization, and CSV export.

## Methodology
### Data cleaning
- Removed records without CustomerID.
- Excluded cancelled invoices.
- Removed transactions with non-positive Quantity or UnitPrice.
- Converted InvoiceDate to datetime.
- Calculated transaction revenue as `Quantity × UnitPrice`.

### RFM features
- **Recency:** Days since the customer's latest purchase, measured against the day after the latest transaction.
- **Frequency:** Number of unique invoices.
- **Monetary:** Total transaction revenue.

RFM features were transformed using `log1p` and standardized with `StandardScaler`. Candidate K-Means models were evaluated for K=2 through 8. The final model used K=2, `random_state=42`, and `n_init=20`.

## Results
### Model evaluation
| Metric | Result |
|---|---:|
| Original transactions | 541,909 |
| Cleaned transactions | 397,884 |
| Customers analyzed | 4,338 |
| Selected clusters | 2 |
| Silhouette score | **0.4329** |

### Customer cluster profiles
| Metric | Cluster 0 | Cluster 1 |
|---|---:|---:|
| Customers | 2,671 | 1,667 |
| Average Recency (days) | 134.14 | 25.88 |
| Median Recency (days) | 96.00 | 16.00 |
| Average Frequency (invoices) | 1.67 | 8.44 |
| Median Frequency (invoices) | 1.00 | 6.00 |
| Average Monetary (£) | 497.74 | 4,548.26 |
| Median Monetary (£) | 363.88 | 2,064.95 |

### Business interpretation
- **Cluster 0 — Occasional / At-Risk Customers:** Higher average recency, lower purchase frequency, and lower average monetary value. This group may be suitable for carefully tested re-engagement campaigns.
- **Cluster 1 — High-Value Active Customers:** More recent purchases on average, higher invoice frequency, and higher average monetary value. Retention and loyalty initiatives may be appropriate.

These are descriptive interpretations of cluster profiles, not ground-truth labels or a supervised churn prediction.

## Visualizations and Output
The completed notebook generates:
- Elbow curve and silhouette-score comparison
- Average Recency, Frequency, and Monetary comparison charts
- PCA two-dimensional customer-segment visualization
- Customer-level CSV export: `customer_rfm_segments.csv`

PCA is used for visual inspection of the standardized RFM data; clustering itself uses all three standardized RFM features.

## How to Run
1. Open `RFM_Customer_Segmentation.ipynb` in Google Colab or Jupyter.
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn ucimlrepo
   ```
3. Load the UCI Online Retail dataset with `ucimlrepo` (dataset ID 352), or provide the downloaded file and adjust the loading cell.
4. Run notebook cells in order.
5. Save the generated `customer_rfm_segments.csv` output.

## Limitations
- Missing CustomerID records, cancelled invoices, and non-positive quantity/price transactions are excluded. Returns and cancellations may need separate treatment in a production workflow.
- Monetary value represents transaction revenue, not profit or customer lifetime value.
- K-Means cluster IDs are arbitrary and may change with different data or settings.
- The two-cluster solution was selected from the tested K range using silhouette comparison; other cluster counts may suit different business objectives.
- Cluster interpretations should be validated with business stakeholders before campaigns or operational decisions.

## Technologies
Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · UCI ML Repository · Jupyter Notebook · Google Colab
