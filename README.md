# Omniverse Dashboard – Brand Voice Integration Across Channels

### 📌 Project Overview
The **Omniverse Dashboard** was initially designed to help the marketing team track digital performance across multiple channels — focusing on **reach, click-through rates (CTR)**, and **conversion metrics**.  
While these KPIs provided a view of marketing effectiveness, they lacked alignment with **actual sales performance**.  

To bridge this gap, I enhanced the dashboard by incorporating **brand voice visibility** — showing how each brand is represented across different communication channels and how these efforts correlate with real-world sales outcomes.

---

### 🎯 Problem Statement
Marketing campaigns were optimized for engagement metrics (CTR, impressions, conversions), but lacked visibility into:
- Which brands were receiving the most marketing focus on each channel  
- How marketing distribution aligned with **sales performance**  
- Where to reallocate focus if a brand underperformed  

This disconnect made it difficult to ensure that **marketing efforts translated into commercial impact**.

---

### ⚙️ Approach
Using a combination of **SQL**, **PySpark**, and **Python (Pandas, Matplotlib, Seaborn)**, I developed an automated workflow that aggregated and visualized product- and brand-level activity across multiple touchpoints:
- **Call channel** – `fsfa_call`  
- **Email channel** – `fsfa_sentemail`  
- **Message channel** – `fsfa_sent_message`  
- **Sampling activity** – `fsfa_callsample`

Each dataset was processed to track:
- **Quarterly brand activity (Q1, Q2, Q3, etc.)**  
- **Product and specialty-level performance**  
- **Channel contribution to total engagement**

The data was transformed into clean summary tables and visualized using **Power BI**, allowing automated tracking of brand distribution and contribution by specialty.

---

### 🧮 Technical Steps
1. Extracted channel-level data using **SQL (Spark)** from Salesforce/Veeva staging tables.  
2. Joined with **product catalog**, **account**, and **specialty mapping tables** for enrichment.  
3. Created **pivot tables** in Python to compute:
   - Number of calls, emails, messages, and samples per product/specialty  
   - Percentage contribution of each brand to total activity per specialty  
4. Automated **visual generation** using `matplotlib` and `seaborn` for validation.  
5. Integrated processed data into **Power BI dashboards** for real-time monitoring.

---

### 📊 Key Features
- Unified **multi-channel performance tracking** (calls, emails, messages, samples)  
- Automated calculation of **brand contribution by specialty**  
- Clear visual insights into **brand focus and voice distribution**  
- Fully automated **ETL pipeline** from SQL to Power BI  
- Country-level filtering (e.g., `nvs_country__c = 'SA'`)  

---

### 💡 Key Insights
- Revealed **uneven brand representation** across communication channels  
- Identified cases where marketing attention didn’t match **sales priorities**  
- Provided a data-driven basis to **rebalance marketing spend and focus**  
- Helped ensure **marketing KPIs** (CTR, reach) aligned with **sales growth objectives**

---

### 🚀 Outcome
- Established **visibility into brand voice** across all engagement channels  
- Empowered marketing teams to **adjust strategies dynamically**  
- Strengthened alignment between **marketing execution and sales performance**  
- Delivered an automated system requiring minimal manual intervention  

---

### 🛠️ Tools & Technologies
- **SQL (PySpark)** – Data extraction and transformation  
- **Python (Pandas, Matplotlib, Seaborn)** – Data manipulation and visualization  
- **Power BI** – Dashboard integration and automation  
- **Data Sources** – `fsfa_call`, `fsfa_sentemail`, `fsfa_sent_message`, `fsfa_callsample`, `fsfa_product_catalog`, `fsfa_account`, `manual_specialty_mapping`, `manual_segment_mapping`

---

### 📈 Impact
This enhancement enabled the marketing and sales teams to make **unified, data-driven decisions**, transforming how campaign performance was interpreted:
- 100% automated brand activity tracking  
- Improved cross-team alignment between **marketing and commercial teams**  
- Measurable uplift in **brand visibility balance** and **strategic decision-making**

---

**Hashtags:**  
`#SQL` `#Python` `#PySpark` `#PowerBI` `#DataAnalytics` `#MarketingAnalytics` `#Automation` `#Omnichannel` `#BrandVoice` `#BI` `#DataDrivenDecisions`
