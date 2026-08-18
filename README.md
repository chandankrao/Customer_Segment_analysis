# Customer Segmentation Analysis using RFM and K-Means Clustering

## Project Overview

Customer Segmentation Analysis is a data analytics project designed to identify different groups of customers based on their purchasing behavior and transaction history.

The project uses **RFM Analysis (Recency, Frequency, Monetary)** to understand customer value and behavior. Customers are categorized into meaningful segments such as Champions, Loyal Customers, New Customers, Potential Loyalists, At Risk, Cannot Lose Them, and Hibernating customers.

In addition to RFM-based segmentation, **K-Means Clustering** is applied to identify natural customer groups based on their purchasing behavior.

The analysis is performed using Python in Jupyter Notebook, and the processed results are exported for creating an interactive **Power BI dashboard**.

## Project Objective

- Clean and preprocess customer transaction data.
- Analyze customer purchasing behavior.
- Calculate Recency, Frequency, and Monetary values.
- Perform RFM customer segmentation.
- Identify high-value, loyal, new, and inactive customers.
- Apply K-Means clustering to discover customer groups.
- Visualize customer behavior.
- Generate meaningful business insights.
- Provide data-driven marketing recommendations.
- Prepare datasets for an interactive Power BI dashboard.

## Dataset

The project uses the **Online Retail Dataset** containing customer transaction information.

### Important Features

| Column | Description |
|---|---|
| InvoiceNo | Unique invoice/transaction number |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Number of products purchased |
| InvoiceDate | Date and time of transaction |
| UnitPrice | Price per product |
| CustomerID | Unique customer identifier |
| Country | Customer's country |

A new feature called `TotalAmount` is created:

`TotalAmount = Quantity × UnitPrice`

## Technologies Used

- Python
- Jupyter Notebook / JupyterLab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- Power BI
- GitHub

## Project Workflow

Raw Dataset → Data Cleaning → Data Preprocessing → Transaction Analysis → RFM Calculation → RFM Scoring → Customer Segmentation → Visualization → K-Means Clustering → Business Insights → Business Recommendations → Power BI Dashboard

## Data Cleaning

The preprocessing includes:

- Checking dataset dimensions and data types.
- Identifying missing values.
- Removing records without `CustomerID`.
- Converting `InvoiceDate` into datetime format.
- Removing duplicate records.
- Identifying cancelled/return transactions.
- Removing invalid quantities and prices.
- Creating `TotalAmount`.
- Creating a valid sales dataset for customer analysis.

## RFM Analysis

### Recency
Measures how recently a customer made a purchase.

**Lower Recency = More Recently Active**

### Frequency
Measures how frequently a customer purchases.

**Higher Frequency = More Frequent Purchases**

### Monetary
Measures the total amount spent by a customer.

**Higher Monetary = Higher Customer Value**

The RFM table contains:

`CustomerID, Recency, Frequency, Monetary`

## RFM Scoring

Each customer receives a score from 1 to 5 for each RFM metric.

The project creates:

`R_Score, F_Score, M_Score, RFM_Score, RFM_Total`

## Customer Segments

Customers are classified into meaningful business segments including:

- **Champions** – Highly engaged, recent, frequent, and high-spending customers.
- **Loyal Customers** – Customers with strong repeat purchasing behavior.
- **New Customers** – Recently acquired customers.
- **Potential Loyalists** – Recent customers with potential to become loyal.
- **At Risk** – Previously valuable customers who have not purchased recently.
- **Cannot Lose Them** – High-value customers who have become inactive.
- **Hibernating** – Customers inactive for a long period.
- **Needs Attention** – Customers requiring further engagement.

## K-Means Clustering

K-Means clustering is applied using:

- Recency
- Frequency
- Monetary

RFM features are transformed using `log1p()` and standardized using `StandardScaler`.

Different values of K are tested, and the **Silhouette Score** is used to evaluate cluster quality.

## Data Visualizations

The notebook includes visualizations such as:

- Recency Distribution
- Frequency Distribution
- Monetary Distribution
- RFM Boxplots
- RFM Heatmap
- Customer Distribution by Segment
- Revenue Contribution by Segment
- RFM Segment Comparison
- Frequency vs Monetary Scatter Plot
- Monthly Revenue Trend
- Country Revenue Analysis
- Product Revenue Analysis
- K-Means Cluster Analysis

## Key Business Insights

### 1. Champions are the most valuable customer segment

Although Champions represent only **21.83% of the customer base**, they contribute approximately **64.59% of total revenue (£5.76 million)**. This shows that a relatively small group of highly engaged customers drives a major portion of business revenue.

### 2. Hibernating customers represent a major reactivation opportunity

Hibernating customers form the largest segment, accounting for approximately **24.76% of customers**, but contribute only **5.89% of revenue**. This indicates a large group of inactive customers who could potentially be converted into active buyers.

### 3. At-Risk customers represent significant recoverable revenue

The At-Risk segment contains **466 customers** and contributes approximately **£765,935 in revenue**. These customers previously demonstrated purchasing value but have not purchased recently, making them an important retention target.

### 4. Potential Loyalists provide an opportunity for future growth

Potential Loyalists account for **553 customers** and generate approximately **£644,990 in revenue**. With appropriate loyalty programs and personalized marketing, many of these customers can potentially be converted into Loyal Customers and Champions.

### 5. Sales are highly concentrated in the UK and peak toward the end of the year

The **United Kingdom generates approximately £7.31 million in revenue**, making it the dominant market. Revenue also increases significantly from **September** and reaches its highest level in **November**, indicating strong seasonal purchasing behavior.

## Business Recommendations

### 1. Develop a VIP retention program for Champions

Provide exclusive discounts, early access to products, personalized recommendations, loyalty rewards, and premium customer service to retain high-value customers and protect the company's major revenue source.

### 2. Launch reactivation campaigns for Hibernating customers

Use personalized emails, comeback discounts, limited-time offers, and product recommendations to encourage inactive customers to make another purchase.

### 3. Implement win-back campaigns for At-Risk customers

Target At-Risk customers with personalized promotions, loyalty incentives, free-shipping offers, and reminders before they become permanently inactive.

### 4. Convert Potential Loyalists into high-value customers

Introduce loyalty points, product bundles, cross-selling, personalized recommendations, and second/third-purchase incentives to move customers from Potential Loyalists to Loyal Customers and eventually Champions.

### 5. Strengthen seasonal and international marketing strategies

Prepare inventory and marketing campaigns before the **September-November peak period**, while also developing targeted campaigns for international markets such as **Germany, France, the Netherlands, and EIRE** to reduce dependence on the UK market.

## Project Outputs

The project generates:

- `customer_rfm_segments.csv` – Customer-level RFM information and segments.
- `segment_summary.csv` – Summary statistics for each segment.
- `monthly_sales.csv` – Monthly revenue information.
- `country_sales.csv` – Revenue information by country.

These files can be imported into Power BI.

## Power BI Dashboard

The dashboard can contain:

### Executive Overview
- Total Revenue
- Total Customers
- Total Orders
- Average Order Value
- Monthly Revenue
- Country Revenue

### Customer Segmentation
- Customer Segment Distribution
- Revenue by Segment
- Customer Count by Segment
- Segment-level RFM metrics

### RFM Analysis
- Recency Analysis
- Frequency Analysis
- Monetary Analysis
- RFM Score Analysis
- Customer Scatter Plot

### Customer Details
- Customer ID
- Recency
- Frequency
- Monetary
- RFM Score
- Customer Segment
- K-Means Cluster

### Product & Geography Analysis
- Top Products
- Revenue by Country
- Product Performance
- Geographic Analysis

## Project Structure

```text
Customer_Segmentation_Analysis/
│
├── Dataset/
│   └── online_retail.csv
│
├── Notebook/
│   └── customer_segment.ipynb
│
├── Dashboard/
│   └── Customer_Segmentation_Dashboard.pbix
│
├── Output/
│   ├── customer_rfm_segments.csv
│   ├── segment_summary.csv
│   ├── monthly_sales.csv
│   └── country_sales.csv
│
├── Images/
│   └── visualization screenshots
│
├── Report/
│   └── project report
│
└── README.md
```

## How to Run

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn openpyxl
```

### 3. Add the Dataset

Place the dataset inside the `Dataset/` folder.

### 4. Open the Notebook

Open:

`Notebook/customer_segment.ipynb`

### 5. Run All Cells

The notebook performs data cleaning, EDA, RFM analysis, segmentation, K-Means clustering, visualization, business insights, recommendations, and CSV export.

### 6. Build the Power BI Dashboard

Import the generated CSV files into Power BI.

## Business Value

This project helps businesses:

- Identify their most valuable customers.
- Improve customer retention.
- Identify customers at risk of leaving.
- Reactivate inactive customers.
- Develop personalized marketing campaigns.
- Increase customer lifetime value.
- Improve customer loyalty.
- Identify high-performing markets.
- Understand seasonal purchasing behavior.
- Make data-driven marketing decisions.

## Future Enhancements

- Customer Lifetime Value prediction.
- Customer churn prediction.
- Personalized recommendation systems.
- Automated marketing campaigns.
- Real-time Power BI dashboard.
- Advanced clustering algorithms.
- Predictive sales forecasting.
- Automated customer segmentation.

## Author

**Chandan K Rao**

B.E. Computer Science and Engineering (Data Science)

Moodlakatte Institute of Technology, Kundapura

## Project Summary

This project demonstrates how customer transaction data can be transformed into actionable business intelligence using **Python, RFM Analysis, K-Means Clustering, Data Visualization, and Power BI**.

**Protect high-value customers → Reactivate inactive customers → Convert promising customers → Strengthen seasonal and international growth.**
"# Customer_Segment_analysis" 
