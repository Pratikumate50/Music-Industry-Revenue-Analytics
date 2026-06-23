# Live Music & Artist Revenue Optimization Case Study (Advanced Excel)

## 📊 Project Overview
This data analytics project engineered a dynamic financial and market segmentation model using a dual-dataset archive of live music touring performances in India. The purpose is to evaluate revenue diversification, find statistical merchandise anomalies, and determine ticket elasticity across primary regional economic hubs.

## 🛠️ Key Analytical Features Implemented
* **Data Cleaning & Engineering:** Resolved multi-genre category inconsistencies (Standardizing Shreya Ghoshal's multi-labeling) and handled missing city attendance data.
* **Outlier Mitigation:** Built an Interquartile Range (IQR) validation matrix to automatically flag anomalous merchandise revenue values (e.g., Successfully isolated Badshah's revenue drop to ₹0).
* **Cross-Tabulated Wildcard Indexing:** Deployed complex `AVERAGEIF` and `SUMIF` wildcard string formulas (`"*"&Cell&"*"`) to cleanly isolate ticket trends out of multi-city string arrays in Column K.
* **Strategic Market Segmentation:** Built logical evaluation formulas (`IF`) classifying cities into Premium Hubs vs. Mass Markets based on a ticket pricing threshold of ₹2,000.

## 📈 Strategic Business Insights Found
1. **Revenue Mix Shares:** Merchandise operations generate **18.46%** of gross earnings, while raw gate entry fees drive **81.54%** of overall capitalization. 
2. **Tour Leverage Metrics:** Active touring artists pull a massive **34.3% higher average merchandise volume** (₹13.65M) compared to static, non-touring baseline profiles (₹10.15M).
3. **Regional Premium Centers:** **Goa** (₹3,393 avg ticket) and **Mumbai** (₹2,025 avg ticket) operate as high-yield premium entertainment destinations.

## 📁 Technical Deliverables
* `Artist_Popularity_Data.xlsx`: Complete dynamic analysis data model featuring clean cell references, logical nested equations, and currency validation layouts.
