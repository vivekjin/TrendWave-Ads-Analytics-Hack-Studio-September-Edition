# 📊 TrendWave Ads Analytics – Hack Studio September Edition

## 🚀 Project Overview
This project analyzes **TrendWave’s ad campaign performance** to identify which demographic segments deliver the best ROI.  
We use **Excel for cleaning and metric creation**, and **Python + SQL in Jupyter Notebook** for deeper analysis and visualization.  

The aim is to provide **insights and recommendations** on budget allocation, ad optimization, and customer acquisition efficiency.  


---

## 🗂 Dataset Overview  
- **Rows**: ~1,144  
- **Columns**: 11 ( raw data )  
- **Key Columns**:  
  - `Impressions` – how many times ads were shown  
  - `Clicks` – how many people clicked  
  - `Spent` – ad spend
  - `Total_Conversion` – enquiries  
  - `Approved_Conversion` – purchases (final sales)  
- **New Metrics Added in Excel**: CTR, CPC, CPM, CVR, CPA  

---

## 🔑 Key Questions Answered
1. Which age and gender groups are responsible for the highest sales and ad spend?  
2. How effective is the campaign in converting impressions into clicks and clicks into sales (CTR & Conversion Rate)?  
3. Are there significant differences in CPA and CPM between demographic segments, and what does this imply for budget optimization?  

---

## 📊 Tools & Libraries
- **Excel** – Data cleaning, formula-based metrics 
- **Python** – pandas, pandasql, matplotlib  
- **SQL** – analysis queries inside notebook    
- **Canvas** – To document and create report in pdf 
---

## 📌 Insights & Recommendations (Summary)
- **CTR = 0.018%** → campaign reached millions but attracted very few clicks.  
- **CVR (Approved) = 2.8%** → most clickers did not convert to buyers.  
- **Males 30–34** → best performing group: highest sales at lowest CPA ($25).  
- **Females 45–49** → worst performing group: highest spend, CPA over $120.  
- **CPM stable (~$0.21–$0.29)** → exposure cost is constant; conversion efficiency drives ROI.  
- **Recommendation**: Shift budget toward 30–34 (M/F) segments, cut spend from 45–49.  

---

## 📄 Deliverables
- **Code**: Repository (zip) with structured files  
- **Documentation**: 11 slide report (docs/report.pdf)  
- **Generated Outputs**: Charts (funnel, sales vs spend, CPA vs CPM)  

---

## 👥 Author
- **Name**: Vivek Kumar 
- **Role**: Data Analyst – Hack Studio Participant (September Edition)  
