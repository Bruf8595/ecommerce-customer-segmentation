# E-commerce Customer Segmentation: RFM Analysis and K-Means Clustering

## Project Overview
This project demonstrates data analysis for an online retail business using the UCI Online Retail dataset. We performed data cleaning, exploratory data analysis (EDA), RFM customer segmentation, and K-Means clustering. The goal is to segment customers for optimized marketing strategies, such as personalized campaigns for VIP clients.

### Project Goals
- Clean and prepare transaction data (approximately 541k records).
- Conduct RFM analysis to segment customers (Recency, Frequency, Monetary).
- Apply K-Means for automated customer clustering.
- Provide business recommendations (e.g., campaigns for inactive customers).
- Visualize sales trends, segments, and clusters.

### Tools and Technologies
- **Programming Language**: Python 3.8+.
- **Libraries**:
  - `pandas`, `numpy`: Data manipulation.
  - `matplotlib`, `seaborn`, `plotly`: Visualization.
  - `scikit-learn`: Clustering (K-Means).
  - `mlxtend`: Association analysis (optional).
- **Environment**: Jupyter Notebook for interactive analysis.

### Analysis Steps
1. **Data Loading and Cleaning**:
   - Removed missing `CustomerID` values (135k rows), negative `Quantity` (8905), and zero/negative `UnitPrice` (40).
   - Added `TotalPrice = Quantity * UnitPrice`.

2. **EDA (Exploratory Data Analysis)**:
   - General stats: ~4k unique customers, ~4k products, average order value ~20 GBP.
   - Trends: Sales trend graph shows seasonality (peak in November-December).

3. **RFM Analysis**:
   - Calculated metrics: Recency (days since last purchase), Frequency (number of transactions), Monetary (total spend).
   - Segmented into 3 groups: VIP (333), Loyal, Sleeping, New.
   - Distribution: Sleeping (~2500 customers), New (~1500), Loyal (~500), Other (small number).

4. **K-Means Clustering**:
   - 4 clusters based on normalized RFM metrics.
   - Cluster characteristics (mean values):
     - Cluster 0: Low Recency, high Monetary (VIP).
     - Cluster 1: Medium values (Loyal).
     - Cluster 2: High Recency (Sleeping).
     - Cluster 3: Low Monetary (New).
   - Visualization: Cluster distribution on Recency vs Monetary scatter plot.

### Results and Insights
- **Key Findings**:
  - 40% of customers are inactive (Recency >200 days), requiring remarketing emails.
  - VIP customers (low Recency, high Monetary) contribute ~60% of revenue—offer exclusive discounts.
  - K-Means identified 4 clusters similar to RFM segments, with inertia ~1500 (optimal 4 clusters via Elbow Method).
- **Recommendations**:
  - Targeted marketing: Promotions for inactive customers; bonuses for new ones.
  - Potential impact: Increase retention by 15% with targeting.
- **Visualizations** (in notebook):
  - Sales trends by month.
  - Segment distribution (bar chart).
  - Clusters (scatter plot).

### How to Run the Project
1. Clone the repository: `git clone https://github.com/Bruf8595/ecommerce-customer-segmentation.git`.
2. Install dependencies: `pip install -r requirements.txt`.
3. Download the dataset: [Online Retail.xlsx](https://archive.ics.uci.edu/dataset/352/online+retail)
4. Launch the notebook: `jupyter notebook analysis.ipynb`.
5. Execute cells sequentially.

### Limitations
- Data limited to 2010-2011, lacking modern trends.
- RFM used 3 groups due to frequency duplicates; log-transformation could improve it.

### Author
Ruslan Zakruzhetskyi
[Email](rusuk264@gmail.com)  
Completion Date: October 2025.

### License
MIT License — free to use with attribution.

---
