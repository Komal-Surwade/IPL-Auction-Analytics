# IPL Auction Business Analytics Dashboard (2014–2020) — MS Excel

![IPL Auction Analytics Dashboard](IPL_Auction_Dashboard_Excel.png)

---

## 📌 Project Overview
An interactive **Executive Business Analytics Dashboard** built in **Microsoft Excel** analyzing **IPL Auction Top Buys (2014–2020)** across 56 player acquisitions and 9 franchises. Designed with an IPL-inspired Royal Navy & Gold visual theme, dynamic Pivot Charts, live formula-linked KPI cards, and multi-dimensional Slicers for instant decision support.

---

## 📊 Key Executive KPIs
* **Total Auction Spend:** ₹427.65 Cr
* **Total Players Bought:** 56 (43 unique players across 7 seasons)
* **Average Player Price:** ₹7.64 Cr
* **Highest Single Bid:** ₹16.00 Cr (Yuvraj Singh — Delhi Daredevils, 2015)

---

## 🔍 Key Business Insights
* **Top Spending Franchise:** **Delhi Capitals** led overall auction expenditure at **₹105.65 Cr**, followed by **Kings XI Punjab** (**₹67.85 Cr**) and **Kolkata Knight Riders** (**₹62.70 Cr**).
* **Most Valued Player Role:** **All-Rounders** commanded the highest share of auction budgets (**₹188.00 Cr**), followed by **Bowlers** (**₹128.35 Cr**) and **Batsmen** (**₹87.80 Cr**).
* **Season Spending Peak:** Auction expenditure peaked in **2018** at **₹83.00 Cr**, with a strong rebound in **2020** (**₹72.75 Cr**).
* **Highest Cumulative Earner:** **Yuvraj Singh** topped cumulative auction earnings across seasons at **₹37.00 Cr**, followed by **Ben Stokes** (**₹27.00 Cr**) and **Glenn Maxwell** (**₹25.75 Cr**).

---

## 🛠️ Excel Techniques & Architecture
* **Data Cleaning & Standardization:** Trimmed leading/trailing whitespaces (`TRIM`), standardized rebranded franchise names (`Delhi Daredevils` $\rightarrow$ `Delhi Capitals`, `Rising Pune Supergiants` $\rightarrow$ `Rising Pune Supergiant`), and structured records into a dynamic Excel Table (`tbl_Auction`).
* **Dynamic Pivot Modeling:** Built 5 connected Pivot Tables (`Pivot_Analysis`) powering franchise spend, role distribution, annual spend trends, Top 10 players, and live KPI metrics.
* **Interactive Controls:** Integrated `TEAM`, `TYPE`, and `YEAR` Slicers linked via **Report Connections** to dynamically filter all KPI cards and visuals simultaneously.
