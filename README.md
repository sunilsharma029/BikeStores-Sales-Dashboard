# 🚲 BikeStores Sales & Performance Dashboard

An interactive **Microsoft Excel Sales Analytics Dashboard** built with
**Power Pivot, Data Modeling, PivotTables, PivotCharts, Slicers, and
Timeline filters**. The project analyzes BikeStores sales and
operational data from **2016--2018**, helping users explore revenue,
product categories, brands, customers, stores, and quarterly sales
trends.

------------------------------------------------------------------------

## 📊 Executive Summary

The dashboard brings key business metrics and interactive analysis into
one Excel workbook.

  ------------------------------------------------------------------------
  KPI                                          Value Description
  --------------------- ---------------------------- ---------------------
  **Total Sales                   **\$8,578,988.88** Revenue reported by
  Revenue**                                          the dashboard

  **Total Units Sold**                     **7,078** Total quantity sold

  **Total Customers**                      **1,445** Customer count
                                                     reported by the
                                                     dashboard

  **Stores**                                   **3** Baldwin Bikes, Santa
                                                     Cruz Bikes, and
                                                     Rowlett Bikes

  **Analysis Period**                 **2016--2018** Three years of sales
                                                     data
  ------------------------------------------------------------------------

*Note: KPI values are reproduced from the project dashboard.
Customer-count methodology (distinct customers versus a row/count
measure) should be confirmed in the workbook before describing this
metric as a unique-customer count.*

------------------------------------------------------------------------

## 🖼️ Dashboard Preview

### 1. Executive Sales Dashboard

The dashboard includes KPI summaries, category and brand sales charts, a
customer performance table, quarterly sales trends, and interactive
filters.

![BikeStores Executive Sales Dashboard](Screenshot/Dashboard.jpeg)

### 2. Power Pivot Data Model

The Excel Data Model connects nine related tables using active
one-to-many relationships.

![BikeStores Power Pivot Relationships](Screenshot/DataModel.png)

------------------------------------------------------------------------

## 🔍 Dashboard Features

-   **KPI Cards:** Total Sales, Total Quantity, and Total Customers.
-   **Category Analysis:** Compare sales across bicycle categories.
-   **Brand Analysis:** Explore revenue contribution by brand.
-   **Customer Analysis:** Review customer-level sales, quantity, and
    order counts.
-   **Quarterly Trend Analysis:** Compare sales and quantity across
    quarters and years.
-   **Brand Slicer:** Filter the dashboard by brand.
-   **Category Slicer:** Focus on selected product categories.
-   **City Slicer:** Explore customer-city selections.
-   **Order Date Timeline:** Filter the report by year, quarter, or
    month.

------------------------------------------------------------------------

## 📈 Key Business Insights

The following observations are based on the analysis supplied with this
project:

1.  **Category Performance**
    -   Mountain Bikes are the largest reported category, with sales of
        approximately **\$3.03M**.
    -   Road Bikes follow with approximately **\$1.85M**.
    -   Cruisers Bicycles and Electric Bikes are also significant
        revenue contributors.
2.  **Brand Contribution**
    -   Trek is the leading brand in the supplied analysis, with
        reported sales of approximately **\$5.13M**.
    -   Electra and Surly are the next major contributors.
3.  **Yearly and Quarterly Trends**
    -   The supplied analysis reports approximately **\$2.71M** in sales
        for 2016 and **\$3.84M** for 2017.
    -   2018 shows stronger sales in the first two quarters than in the
        later quarters in the displayed trend.
4.  **Customer Performance**
    -   The customer leaderboard compares sales amount, quantity, and
        order count.
    -   Customer rankings can change when slicers or the date timeline
        are applied.

*These insight values are project analysis figures. Recheck them against
the unfiltered workbook before using them in a formal business report.*

------------------------------------------------------------------------

## 🧩 Data Model & Relationships

The workbook contains nine related tables:

-   `brands`
-   `categories`
-   `products`
-   `stocks`
-   `customers`
-   `orders`
-   `order_items`
-   `staffs`
-   `stores`

### Active Relationships

  -------------------------------------------------------------------------------
  Many-side table and key     Lookup table and key        Purpose
  --------------------------- --------------------------- -----------------------
  `order_items[order_id]`     `orders[order_id]`          Connects order line
                                                          items to order headers

  `order_items[product_id]`   `products[product_id]`      Connects sold items to
                                                          product details

  `orders[customer_id]`       `customers[customer_id]`    Connects orders to
                                                          customers

  `orders[staff_id]`          `staffs[staff_id]`          Connects orders to
                                                          sales staff

  `orders[store_id]`          `stores[store_id]`          Connects orders to
                                                          store locations

  `products[brand_id]`        `brands[brand_id]`          Connects products to
                                                          brands

  `products[category_id]`     `categories[category_id]`   Connects products to
                                                          categories

  `stocks[product_id]`        `products[product_id]`      Connects stock records
                                                          to products

  `stocks[store_id]`          `stores[store_id]`          Connects stock records
                                                          to stores
  -------------------------------------------------------------------------------

The relationships shown in the supplied Power Pivot screenshot are
active. The model supports analysis across sales transactions, products,
customers, staff, stores, and stock.

------------------------------------------------------------------------

## 🏗️ Repository Structure

``` text
BikeStores/
│
├── Data/
│   ├── production.brands.csv
│   ├── production.categories.csv
│   ├── production.products.csv
│   ├── production.stocks.csv
│   ├── sales.customers.csv
│   ├── sales.orders.csv
│   ├── sales.order_items.csv
│   ├── sales.staffs.csv
│   └── sales.stores.csv
│
├── Screenshot/
│   ├── Dashboard.jpeg
│   └── DataModel.png
│
├── BikeStoreReport.xlsx
└── README.md
```

*Keep the repository structure and filenames consistent with the actual
files in your project folder. If you do not intend to publish the source
CSV files, remove the `Data/` entries above and explain how the workbook
data is provided.*

------------------------------------------------------------------------

## ▶️ How to Use the Project

### Requirements

-   Microsoft Excel 2016, 2019, 2021, or Microsoft 365 desktop edition.
-   Power Pivot / Excel Data Model support enabled.

### Steps

1.  Clone or download this repository.
2.  Open `BikeStoreReport.xlsx` in the Excel desktop application.
3.  Open **Sheet2** to view the main Sales Dashboard.
4.  Use the slicers to filter by brand, category, and city.
5.  Use the order-date timeline to explore different periods.
6.  Open **Sheet1** to review the supporting PivotTables and summaries.
7.  To inspect the relationships, select **Power Pivot → Manage** or
    **Data → Manage Data Model** (menu names can vary by Excel version).

------------------------------------------------------------------------

## 🛠️ Tools & Skills Demonstrated

-   **Microsoft Excel:** PivotTables, PivotCharts, Slicers, Timelines
-   **Power Pivot:** Data Model and relationship management
-   **Data Modeling:** Relational tables and one-to-many relationships
-   **Data Analysis:** Sales, product, brand, customer, and quarterly
    trend analysis
-   **Data Visualization:** KPI cards, charts, and interactive dashboard
    reporting
-   **Business Intelligence:** Performance monitoring and business
    reporting

------------------------------------------------------------------------

## 👤 About

I'm **Sunil Sharma**, an aspiring Data Analyst interested in data
analysis, data modeling, and business intelligence. This project
demonstrates how Excel and Power Pivot can turn relational business data
into an interactive sales performance dashboard.

## 📬 Contact

- 📧 **Email:** [sunilsharma.analytics@gmail.com](mailto:sunilsharma.analytics@gmail.com)
- 📱 **Phone:** +91 9352628954
- 💼 **LinkedIn:** [linkedin.com/in/sunil-sharma-31003143a](https://www.linkedin.com/in/sunil-sharma-31003143a)
- 🐙 **GitHub:** [github.com/sunilsharma029](https://github.com/sunilsharma029)

------------------------------------------------------------------------

## ⚠️ Data & Privacy Note

Before making this repository public, review the source CSV files.
Remove or anonymize personal information such as customer names, email
addresses, phone numbers, and street addresses. Only publish data you
have permission to share.

------------------------------------------------------------------------

*If you find this project useful, feel free to explore the workbook and
share feedback.*
