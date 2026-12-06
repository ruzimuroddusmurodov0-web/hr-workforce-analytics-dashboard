# 📊 HR Workforce & Attrition Analytics Dashboard

An interactive, multi-tab Microsoft Excel dashboard designed to analyze employee headcount, attrition trends, departmental turnover, performance distribution, and workforce diversity across a dataset of **785 employees**.
<img width="1338" height="717" alt="Screenshot 2026-12-06 182319" src="https://github.com/user-attachments/assets/a81cf0d5-e9d3-4ed7-a8ff-ad3b7b26abca" />


---

## 🎯 Project Objective
HR teams and leadership need clear visibility into workforce retention, hiring momentum, and employee performance to reduce turnover costs and improve talent management. This project transforms raw HR records into an executive-ready, self-service dashboard saved in a macro-free `.xlsx` format for seamless cross-device access without security prompts.

---

## 📌 Executive KPIs
- **Total Employees:** `785`
- **Active Employees:** `561` (`71.5%` retention)
- **Attrition Count & Rate:** `224` employees (`28.5%` overall turnover rate)
- **Average Tenure:** `5 Years`
- **Gender Diversity:** `59%` Male / `41%` Female

---

## 🔍 Key Analytical Insights
1. **High-Risk Attrition Departments:**
   - **Sales (`40%`)** and **Marketing (`31%`)** experience the highest employee turnover rates, followed by **Operations (`29%`)**.
   - **HR (`13%`)** and **Finance (`18%`)** demonstrate the strongest employee retention.
2. **Workforce Headcount Composition:**
   - **Operations (`222` employees, `28.3%`)** and **Sales (`181` employees, `23.1%`)** account for more than half of the total workforce.
3. **Monthly Headcount Growth:**
   - Active headcount shows consistent upward growth throughout the year, scaling from **42** in January to **561** in December.
4. **Performance Rating Distribution:**
   - A significant share of employees fall into **Poor (`288`)** and **Needs Improvement (`224`)** tiers compared to **Exceeds Expectations (`91`)** and **Outstanding (`35`)**, signaling an immediate opportunity for targeted training and performance coaching.
5. **Regional Distribution:**
   - Workforce distribution across major hubs (**Delhi**, **Hyderabad**, **Pune**, **Mumbai**, **Chennai**, **Gurugram**, and **Bengaluru**) remains balanced between **106 and 126 employees** per location.

---

## 🗂 Workbook Architecture
The Excel workbook (`hr-workforce-dashboard.xlsx`) is structured into three interconnected tabs with custom in-document navigation buttons:
- **`Dashboard`:** Executive visual layer featuring 6 KPI cards, 6 dynamic PivotCharts, and 5 interactive Slicers (`Department`, `Job Level`, `Location`, `Year`, and `Month`).
- **`Summary`:** Backend PivotTable aggregation engine powering all charts and KPI metrics dynamically.
- **`Database`:** Cleaned employee master dataset (`785` records) enriched with calculated time and tenure columns (`Year`, `Month`, `Tenure`).

---

## 🛠 Tools & Techniques Used
- **Microsoft Excel:** PivotTables, PivotCharts, Custom Slicers, Report Connections, Dynamic KPI Cards, and Custom In-Document Hyperlink Navigation.
- **Data Preparation:** Feature engineering (`Hire Date` parsing into `Year`, `Month`, and `Tenure`) and structured tabular formatting.

---

## 🚀 How to Use
1. Download [`hr-workforce-dashboard.xlsx`](hr-workforce-dashboard.xlsx) from this repository.
2. Open the file in Microsoft Excel (macro-free `.xlsx` format — no security warnings or macro enabling required).
3. Use the top Slicers (**Department**, **Job Level**, **Location**, **Year**, **Month**) to filter all visuals dynamically, or switch views via the left navigation sidebar (**Dashboard**, **Summary**, **Database**).
