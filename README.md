# Advanced Retail Analytics & Diagnostic Dashboards 📊🔎

This project is an advanced Business Intelligence solution developed in **Power BI**. Building upon standard reporting, this project introduces deep-dive diagnostic capabilities using drill-through functionalities. It is designed to take raw transactional data and transform it into actionable, multi-layered insights for different levels of business stakeholders.

## 👤 Author & Group Information
* **Name:** German Eduardo Meins Aguila
* **Student ID:** NF1028738
* **Group:** 5
*(Note: This project was developed as part of Assignment 2).*

---

## 📂 Project Structure

### Power BI & Visuals
* **`Group5_Assn2.pbix`**: The main Power BI Desktop file containing the complete data model, ETL steps, DAX measures, and all report pages.
* **`Excecutive dashboard.png`**: High-level KPI tracking for leadership.
* **`Customer dashboard.png`**: Customer segmentation and demographic insights.
* **`Product dashboard.png`**: Inventory and category performance.
* **`Diagnostic drill throught dashboard.png`**: A specialized page designed for granular root-cause analysis.

### Datasets (Star Schema Model)
The underlying architecture utilizes a highly optimized **Star Schema**:
* **Fact Table:** `FactOrders.csv` (Core transactional data: Sales, Quantity, Discount, Profit).
* **Dimension Tables:** * `DimCustomer.csv` (Customer segments, geography).
  * `DimDate.csv` (Time intelligence bridging).
  * `DimProduct.csv` (Product hierarchies: Category, Sub-Category).
  * `DimRegion.csv` (Regional mappings).

---

## 🚀 Key Dashboards & Features

### 1. Executive Dashboard
Provides a macro-level view of the business's health, allowing C-suite executives to monitor top-line revenue, overall profit margins, and year-over-year trends.
![Executive Dashboard](catches/Excecutive%20dashboard.png)

### 2. Customer Dashboard
Analyzes purchasing behavior across different consumer segments and regions, helping marketing teams identify high-value clients and geographic hotspots.
![Customer Dashboard](catches/Customer%20dashboard.png)

### 3. Product Dashboard
Evaluates the catalog's performance by tracking which products and categories are driving revenue and which are causing profit leaks.
![Product Dashboard](catches/Product%20dashboard.png)

### 4. Diagnostic Drill-Through Dashboard (Advanced Feature)
This specialized page demonstrates advanced Power BI interactivity. Users can right-click on specific data points (e.g., an underperforming region or a highly profitable product) from the other dashboards and "drill through" to this page to see the granular, underlying factors driving that specific metric.
![Diagnostic Drill-Through](catches/Diagnostic%20drill%20throught%20dashboard.png)

---

## 📋 Requirements & Setup

To explore the interactive dashboards:

1. Download and install the latest version of [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Free).
2. Clone this repository:
   ```bash
   git clone <your-gitlab-repository-url>