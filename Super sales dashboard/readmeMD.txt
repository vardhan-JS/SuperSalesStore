# Super Store Sales Dashboard

An interactive **Power BI** dashboard that analyzes Super Store sales performance across regions, customer segments, product categories, shipping modes, and payment modes, with a year-on-year comparison of monthly sales and profit.

![Dashboard Preview](images/dashboard.png)

## Table of Contents

- [Project Overview](#project-overview)
- [Key Metrics](#key-metrics)
- [Tools and Technologies](#tools-and-technologies)
- [Data Cleaning and Preparation](#data-cleaning-and-preparation)
- [Dashboard Visualizations](#dashboard-visualizations)
- [Key Insights](#key-insights)
- [Repository Structure](#repository-structure)
- [How to Use](#how-to-use)
- [Author](#author)

## Project Overview

The goal of this project is to turn raw Super Store transaction data into a clear, single-page dashboard that helps business users quickly answer questions such as:

- How much are we selling, and how profitable is it?
- Which categories, sub-categories, and customer segments drive revenue?
- How do sales and profit trend month by month, and how does 2020 compare with 2019?
- Which shipping and payment modes are most used?
- How do results differ across the Central, East, South, and West regions?

## Key Metrics

| Metric | Value |
|---|---|
| Total Sales | 1.57M |
| Total Profit | 175K |
| Total Quantity | 22K |
| Average Delivery Days | 4 |

## Tools and Technologies

- **Power BI Desktop** for data modeling and dashboard design
- **Power Query** for data cleaning and transformation
- **Microsoft Excel** as the data source

## Data Cleaning and Preparation

The raw Excel data was cleaned and prepared in Power Query before building the visuals:

- Removed duplicate records
- Handled missing and null values
- Corrected data types (dates, numbers, text)
- Standardized column names and field values
- Created date fields (year and month) to support the year-on-year analysis
- Calculated delivery days from the order and ship dates

## Dashboard Visualizations

| Visual | Purpose |
|---|---|
| KPI cards | Show total sales, total profit, quantity, and average delivery days at a glance |
| Region slicer | Filters the entire dashboard by Central, East, South, or West |
| Monthly sales, year on year | Area chart comparing monthly sales for 2019 and 2020 |
| Monthly profit, year on year | Area chart comparing monthly profit for 2019 and 2020 |
| Sum of sales by segment | Donut chart of Consumer, Corporate, and Home Office |
| Sum of sales by payment mode | Donut chart of COD, Online, and Cards |
| Sales by category | Bar chart of Office Supplies, Technology, and Furniture |
| Sales by sub-category | Bar chart of the top sub-categories |
| Sales by ship mode | Bar chart of Standard, Second, First, and Same Day |

## Key Insights

- **Segments:** Consumer is the largest segment at 48% of sales, followed by Corporate (33%) and Home Office (19%).
- **Categories:** Office Supplies leads at 0.64M, ahead of Technology (0.47M) and Furniture (0.45M).
- **Sub-categories:** Phones (197K), Chairs (182K), and Binders (175K) are the top performers.
- **Shipping:** Standard Class is the most used ship mode at 0.91M, well ahead of Second Class (0.31M), First Class (0.24M), and Same Day (0.10M).
- **Payment:** Cash on Delivery is the most common payment mode at 43%, followed by Online (35%) and Cards (22%).
- **Trends:** Sales rise toward the end of the year in both years, and profit is more volatile month to month, with visible dips around April and November.

## Repository Structure

```
super-store-sales-dashboard/
├── images/
│   └── dashboard.png          # Dashboard screenshot
├── data/
│   └── SuperStore.xlsx        # Source dataset
├── SuperStoreDashboard.pbix   # Power BI report file
└── README.md
```

## How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/super-store-sales-dashboard.git
   ```
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
3. Open `SuperStoreDashboard.pbix`.
4. If Power BI cannot find the data, go to **Home > Transform data > Data source settings** and point the source to `data/SuperStore.xlsx`.
5. Use the region slicer to filter the dashboard.

