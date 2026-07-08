
# 📊 Retail Sales Performance Dashboard — Power BI

An end-to-end Power BI dashboard analyzing 3,500+ retail transactions (2020–2024) across products, promotions, and customer regions — built to surface revenue drivers, product performance, and period-over-period trends for retail decision-making.

<img width="596" height="340" alt="image" src="https://github.com/user-attachments/assets/4bb22854-c216-4725-af8c-e6b1c155bf7d" />

<img width="851" height="335" alt="image" src="https://github.com/user-attachments/assets/c6a979d8-c594-4d1e-bc1a-3740805dd112" />
<img width="852" height="340" alt="image" src="https://github.com/user-attachments/assets/7916c130-44f4-47b5-8cd2-3b4d6b6b74c0" />
<img width="624" height="340" alt="image" src="https://github.com/user-attachments/assets/6a8c0239-8604-4a20-a9c7-159bb38164d3" />





---

## 🔍 Overview

This dashboard turns a raw multi-sheet retail dataset (customers, products, promotions, and transactions) into a 3-page interactive report covering high-level KPIs, product-level deep dives, and side-by-side period comparisons.

**Key numbers from the dataset:**
| Metric | Value |
|---|---|
| Total Revenue | ₹12.9 Cr (~₹129.5M) |
| Total Transactions | 3,510 |
| Units Sold | 7,125 |
| Date Range | Jan 2020 – Jan 2024 |
| Top Category | Electronics (~74% of revenue) |
| Promotion Usage | ~20.5% of transactions |

---

## 🗂️ Data Model

Star-schema style model built from a single Excel workbook with four source tables:

| Table | Role | Key Fields |
|---|---|---|
| `Sheet3` (Fact Table) | Transactions | Date, CustomerID, PromotionID, ProductID, Units Sold |
| `Dim Product` | Product dimension | ProductID, Product Name, Product Line, Price (INR) |
| `Dim Customers` | Customer dimension | Customer ID, Name, City, State |
| `Dim Promotion` | Promotion dimension | PromotionID, Promotion Name, Ad Type, Discount Type |

**Derived via DAX/Power Query** (not present in raw source): Price Per Unit, Total Sales, Discount %, Discount Value, Net Sales, Profit.

Two independent date tables (`DATE TABLE 1`, `DATE TABLE 2`) power the Performance Comparison page, enabling side-by-side comparison between two user-selected periods.

---

## 📄 Report Pages

### 1. Executive Overview
- KPI cards: Total Sales, Net Sales, Total Orders, Total Quantity Sold
- Sales Trend by Period (line chart)
- Sales vs. Profit (scatter chart)
- Average Discount Value by Promotion Category
- Top 5 Sales by Product Category
- Year slicer

### 2. Product Performance
- Top 5 / Bottom 5 Products by Sales
- Top 5 / Bottom 5 Products by Quantity Sold
- Top 5 / Bottom 5 Products by Profit

### 3. Performance Comparison
- Dual date-range slicers for custom period-vs-period comparison
- Total Sales, Total Profit, and Total Quantity Sold side by side across the two selected periods

---

## 💡 Key Insights

- **Electronics dominates the portfolio**, contributing ~₹9.5 Cr of the ₹12.9 Cr total revenue — the next largest category (Home Appliances) trails at under ₹1.3 Cr.
- **The top 5 products by revenue are all electronics** (iPhone 14, MacBook Air, Sony Bravia TV, Galaxy S21, HP Pavilion), indicating heavy revenue concentration in a small SKU set.
- **Only ~1 in 5 transactions used a promotion**, suggesting significant headroom to analyze whether promoted vs. non-promoted baskets differ in size or margin.
- Revenue held steady in the ₹29–35M/year range from 2020–2023 before the dataset cuts off in early 2024.

---

## 🛠️ Tech Stack

- **Power BI Desktop** — data modeling, DAX measures, report design
- **Power Query** — data transformation and calculated fields
- **Excel** — raw source data (multi-sheet workbook)
- **DAX** — custom measures for sales, profit, and discount calculations

---

## 🚀 How to Use

1. Clone this repository
2. Open `Sales.pbix` in Power BI Desktop
3. Update the data source path to point to your local copy of `Store_Data.xlsx`
4. Refresh the data model

---

## 📌 Future Improvements

- [ ] Standardize `PromotionID` field type at the source (currently mixes text and numeric values)
- [ ] Add a custom tooltip page for product-level drill-through
- [ ] Apply a custom color theme aligned to brand/category colors
- [ ] Flag or exclude the incomplete 2024 data stub in trend visuals
- [ ] Add YoY % growth indicators to KPI cards

---

## 📬 Contact

**Rishabh Singh**
B.Tech CSE, KIIT University
[GitHub](https://github.com/rishabhofficial005-alt)
