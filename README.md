# 🟡 Blinkit Sales Analysis Dashboard (Power BI)

An interactive **Power BI dashboard** that analyses Blinkit (India's last-minute delivery app) grocery sales data across items, outlets, locations and customer ratings.

---

## 📌 Project Overview

This project explores the **BlinkIT Grocery Data** to understand:

- How sales have changed over the years
- Which item types and fat-content categories drive the most revenue
- How outlet size, outlet type and location tier (Tier 1/2/3) affect sales
- Which products are rated higher or lower, and how that relates to sales

The report has **4 interactive pages** with slicers, drill-through style navigation buttons (Back / Reset), and conditional formatting.

---

## 🎯 Objectives

1. Track overall sales performance, ratings and number of items sold
2. Compare sales across **Low Fat vs Regular** items
3. Identify **top and bottom performing item types**
4. Compare **outlet size, outlet type and location tier** contribution to sales
5. Give business users a clean, filterable dashboard for decision-making

---

## 📊 Dashboard Pages

### Page 1 – Overall Sales Performance
- KPI cards: **Total Sales, Average Rating, No. of Items**
- Sales trend by **Outlet Establishment Year** (line chart)
- **Sales by Item Fat Content** (donut chart)
- **Sales by Item Type** (bar chart)
- Slicers: Outlet Location Type, Outlet Size, Outlet Type
- Navigation buttons to the other pages and a Reset button

### Page 2 – Fat Content and Outlet Location Sales
- Total sales comparison of **Low Fat vs Regular** items (pie chart)
- Percentage share of each fat-content type (area chart)
- Sales across **Tier 1, Tier 2, Tier 3** locations (column chart)
- Matrix: Sales by Outlet Location Type split by Item Fat Content
- Slicers: Item Type, Outlet Type

### Page 3 – Item Type Performance and Ratings
- Sales across all 16 item types, sorted high to low (funnel chart)
- Top 5 and lowest-selling item types (treemap)
- Table comparing **average rating** and **average sales** per item type, with conditional formatting to highlight low performers
- Slicers: Outlet Identifier, Item Fat Content

### Page 4 – Outlet Size and Outlet Type Contribution
- Outlet types with the highest and lowest total sales (bar chart)
- Outlet Type within each Outlet Location Type (matrix)
- Total sales, average sales, number of items and average rating by Outlet Type (table)
- Outlet Size share of total sales (donut chart)
- Slicers: Item Type, Outlet Size

---

## 🗂️ Dataset

**Table:** `BlinkIT Grocery Data`

| Column | Description |
|---|---|
| Item Fat Content | Low Fat / Regular (cleaned values) |
| Item Type | Category of the product (16 types) |
| Outlet Identifier | Unique ID of the outlet |
| Outlet Establishment Year | Year the outlet was started |
| Outlet Size | Small / Medium / High |
| Outlet Location Type | Tier 1 / Tier 2 / Tier 3 |
| Outlet Type | Type of outlet (Grocery Store / Supermarket Types) |
| Sales | Sales amount |
| Rating | Customer rating |
| No of Items | Number of items (measure) |

---

## 🛠️ Tools & Skills Used

- **Power BI Desktop** – data modelling, DAX measures, dashboard design
- **Power Query** – data cleaning (e.g. standardising Item Fat Content values)
- **DAX** – measures for Sales, Rating, No. of Items, Variation
- **Visuals** – KPI cards, line, bar, column, pie, donut, area, funnel, treemap, matrix, slicers, bookmarks/buttons
- **Custom visual** – Variance chart (Zebra BI-style PnA Variance)

---

## 📸 Screenshots

> Add your dashboard screenshots in a `/images` folder and link them here.

| Page 1 – Overall Sales | Page 2 – Fat Content & Location |
|---|---|
| ![Page 1](images/page1.png) | ![Page 2](images/page2.png) |

| Page 3 – Item Type & Ratings | Page 4 – Outlet Size & Type |
|---|---|
| ![Page 3](images/page3.png) | ![Page 4](images/page4.png) |

---

## 🔍 Key Insights

> Fill these with the actual numbers from your report.

- Total sales: **₹ ____**, average rating: **____**
- Top item types by sales: **____, ____, ____**
- **Low Fat vs Regular** share of sales: **__% / __%**
- Best performing location tier: **Tier __**
- Best performing outlet type: **____**
- Outlet size contributing the most sales: **____**

---

## ▶️ How to Open the Project

1. Download or clone this repository
2. Install **Power BI Desktop** (free)
3. Open `Blinkit_project.pbix`
4. Use the slicers and navigation buttons to explore the pages

```bash
git clone https://github.com/rajeshwaranganesan29-star/<repo-name>.git
```

---

## 📁 Repository Structure

```
├── Blinkit_project.pbix     # Power BI report
├── images/                  # Dashboard screenshots
└── README.md
```

---

## 👤 Author

**Rajeshwaran G**
- 🔗 LinkedIn: [rajeshwaran-g](https://www.linkedin.com/in/rajeshwaran-g)
- 💻 GitHub: [rajeshwaranganesan29-star](https://github.com/rajeshwaranganesan29-star)
- 📧 rajeshwaranganesan29@gmail.com

⭐ If you found this project useful, please star the repository!
