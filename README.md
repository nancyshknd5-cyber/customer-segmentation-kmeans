# Customer Segmentation using K-Means Clustering

This project applies K-Means clustering to segment retail/mall customers into
distinct groups based on their **Age**, **Annual Income**, and **Spending Score**.
The goal is to identify actionable customer segments that a business could use
for targeted marketing (e.g. loyalty programs, premium offers, re-engagement
campaigns).

## Dataset

The dataset (`store_customers.csv`) contains the following columns used in
this analysis:

| Column | Description |
|---|---|
| `Age` | Customer's age |
| `Annual Income (k$)` | Customer's annual income in thousands of dollars |
| `Spending Score (1-100)` | Score assigned based on customer spending behavior |

Rows with missing values are dropped before clustering.

## Approach

1. **Preprocessing** — Selected the three numeric features and removed missing
   values. Applied `StandardScaler` to normalize all features to the same
   scale, since Age, Income, and Spending Score have very different numeric
   ranges and K-Means is distance-based.
2. **Choosing k** — Ran K-Means for `k = 2` through `10` and evaluated each
   using **inertia** (within-cluster sum of squares) and **silhouette score**
   to judge cluster separation and cohesion.
3. **Final model** — Selected `k = 5`. While the silhouette score is
   statistically highest at `k = 2`, that split is too coarse to be useful for
   marketing purposes. `k = 5` produces more distinct, actionable segments
   while still maintaining reasonable cluster quality.
4. **Cluster profiling** — Computed the average Age, Income, and Spending
   Score per cluster to interpret what each segment represents.
5. **Visualization** — Plotted clusters across feature pairs (Age vs Income,
   Age vs Spending Score, Income vs Spending Score) to visually confirm
   separation.

## Cluster Interpretation

| Cluster | Profile | Suggested Strategy |
|---|---|---|
| 0 | Younger, lower income, high spending | Budget-friendly promotions, loyalty incentives |
| 1 | Older, high income, low spending | Re-engagement campaigns, personalized outreach |
| 2 | Younger-to-mid age, moderate income, moderate spending | General marketing, upsell opportunities |
| 3 | Mid-age, moderate-to-high income, moderate spending | Cross-sell mid-tier products |
| 4 | Mid-to-older age, high income, lower spending | Premium/VIP targeted offers |

*(Exact numbers per cluster are printed by the script and may shift slightly
depending on the dataset used.)*

## Tech Stack

- Python
- pandas
- scikit-learn (`KMeans`, `StandardScaler`, `silhouette_score`)
- matplotlib

## How to Run

1. Install dependencies:
   ```bash
   pip install pandas scikit-learn matplotlib
   ```
2. Update the CSV file path in the script to point to your local dataset.
3. Run the script:
   ```bash
   python customer_segmentation.py
   ```
4. The script will print:
   - Inertia and silhouette score for k = 2 to 10
   - Average Age/Income/Spending Score per final cluster
   - Scatter plots comparing clusters across feature pairs

## Possible Improvements

- Use PCA to visualize all 3 features in a single 2D/3D projection
- Try alternative clustering algorithms (DBSCAN, Hierarchical Clustering) for comparison
- Deploy as an interactive dashboard (Streamlit) for business users to explore segments

## License

MIT# customer-segmentation-kmeans
Customer segmentation using K-Means clustering on age, income, and spending score — includes feature scaling, k-selection via silhouette analysis, and cluster profiling.
