# 🛒 Superstore Sales Dashboard | Power BI

An interactive **Power BI dashboard** that analyzes Superstore sales data to uncover insights on **sales, profit, discounts, and quantity** across regions, categories, and customer segments. 📊✨

---

## 🎥 Project Demo Video

> 🔗 **Video Link:** [Add your video link here](YOUR_VIDEO_LINK)

<!-- Example: [![Watch the demo](screenshots/thumbnail.png)](https://youtu.be/your-video-id) -->

---

## 📸 Screenshots

### 📈 Sales Overview
> 🔗 **Screenshot Link:** [Add screenshot link here](YOUR_SCREENSHOT_LINK)

<!-- ![Sales Overview](screenshots/sales-overview.png) -->

### 📋 Order Details
> 🔗 **Screenshot Link:** [Add screenshot link here](YOUR_SCREENSHOT_LINK)

<!-- ![Order Details](screenshots/order-details.png) -->

---

## 📌 Project Overview

This project turns raw retail transaction data into an easy-to-read, interactive report. It helps business users quickly answer questions like:

- 💰 Which product categories generate the most revenue?
- 🌍 Which regions are the most (and least) profitable?
- 🏷️ How do discounts affect profit?
- 📦 What are the total quantities sold, by segment and category?

---

## 🗂️ Dataset

| Detail | Info |
|---|---|
| 📁 File | `SampleSuperstore.csv` |
| 🧾 Records | ~9,994 orders |
| 🧱 Columns | 13 |

**Columns:** Ship Mode, Segment, Country, City, State, Postal Code, Region, Category, Sub-Category, Sales, Quantity, Discount, Profit

---

## 📑 Dashboard Pages

### 1️⃣ Sales Overview
- 🎛️ **Slicers:** Filter by **Category** (dropdown) and **Region** (Central, South, East, West)
- 🔢 **KPI Cards:**
  - 💵 Total Sales: **1.87M**
  - 🏷️ Average Discount: **15.82%**
  - 📈 Total Profit: **226.10K**
  - 📦 Total Quantity: **31K**
- 📊 **Total Revenue by Product Category** (Consumer & Corporate segments)
- 🗺️ **Profit by Region** (Consumer & Corporate segments)

### 2️⃣ Order Details
- 📋 **Detailed Order Information** table with:
  - Shipping Mode, Region, State, Segment
  - Category and Sub-Category
  - Total Sales, Total Quantity, Total Profit
- ➕ Grand totals shown at the bottom of the table

---

## 🔍 Key Insights

- 🥇 **Technology** leads in revenue (~0.65M), followed by Furniture (~0.62M) and Office Supplies (~0.59M).
- 🌟 **West** is the most profitable region (~92K), followed by East (~65K), South (~42K) and Central (~27K).
- ⚠️ Some sub-categories (e.g., Bookcases, Binders, Tables in certain states) show **negative profit**, which points to discount or pricing issues worth reviewing.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| 🟡 **Power BI Desktop** | Dashboard design & visualization |
| 🧮 **DAX** | Measures (Total Sales, Total Profit, Avg Discount, etc.) |
| 🔄 **Power Query** | Data cleaning & transformation |
| 📄 **CSV** | Data source |

---

## 🚀 How to Run

1. 📥 **Clone** this repository
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```
2. 📂 Open `project_1.pbix` in **Power BI Desktop**
3. 🔄 If prompted, update the data source path to point to `SampleSuperstore.csv`
4. 🎉 Explore the dashboard using the slicers and pages!

---

## 📁 Repository Structure

```
📦 your-repo-name
 ┣ 📄 project_1.pbix          # Power BI report file
 ┣ 📄 SampleSuperstore.csv    # Dataset
 ┣ 📂 screenshots             # Dashboard images
 ┗ 📄 README.md               # Project documentation
```

---

## 🔮 Future Improvements

- 📅 Add time-based analysis (monthly/yearly trends)
- 🏙️ Add city-level and state-level map visuals
- 🎯 Add profit margin and discount-impact analysis
- 📱 Optimize the mobile layout

---

## 👤 Author

**Your Name**
- 💼 LinkedIn: [your-linkedin](YOUR_LINKEDIN_LINK)
- 🐙 GitHub: [your-username](https://github.com/your-username)
- 📧 Email: your.email@example.com

---

⭐ If you found this project helpful, please give it a **star**! ⭐
