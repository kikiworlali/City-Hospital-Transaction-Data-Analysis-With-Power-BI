# Project Report: Enhancing Financial and Operational Decision-Making through Data Analytics

## 1. Project Introduction
This project was initiated for **City Hospital**, a well-respected medical institution seeking to transition from intuition-based management to a data-driven operational model. Historically, City Hospital relied on anecdotal evidence and historical manual trends to make financial and operational decisions. This project aims to bridge the gap between raw transactional data and strategic executive action by leveraging **Power BI** for advanced data visualization and business intelligence.

## 2. Project Overview
The primary objective of this project is to provide City Hospital's leadership with a centralized, real-time view of their financial performance and operational efficiency.

### **Problem Statement**
The hospital lacked a unified platform to monitor financial health. This fragmentation resulted in:
* Inefficiencies in resource allocation.
* Inability to identify emerging financial trends.
* Difficulty in making proactive, rather than reactive, decisions.

### **Scope of Work**
The project involved the end-to-end development of a Business Intelligence solution, encompassing:
* **Data Cleaning:** Managing inconsistencies and null values within the transaction records.
* **Data Modeling:** Establishing a robust "Star Schema" to link facts (transactions) with dimensions (dates, departments, etc.).
* **KPI Development:** Using DAX (Data Analysis Expressions) to calculate critical metrics such as total revenue, patient volume, and department performance.

## 3. Detailed Analysis Write-Up
The analysis followed a rigorous data engineering and visualization workflow to ensure accuracy and clarity.

### **Data Transformation (Power Query)**
The raw hospital transaction data was processed using Power Query to ensure high data quality. Key actions included:
* **Quality Profiling:** Utilizing "Column Quality" tools to identify valid, error-prone, and empty data points.
* **Filtering:** Removing null values that could skew financial totals or departmental averages.
* **Normalization:** Structuring the data into Fact and Dimension tables to optimize performance for high-volume querying.

### **Dashboard Engineering**
The final Power BI dashboard was designed to provide both high-level KPIs and granular drill-down capabilities:
* **Financial Performance:** Tracking revenue streams across various services and time periods.
* **Operational Volume:** Analyzing patient transaction frequency to identify peak hours or seasons.
* **Data Integrity Monitoring:** Implementing visual checks to ensure that the data being analyzed is clean and reliable.

## 4. Recommendations
Based on the analysis and the newly established reporting framework, the following strategic actions are recommended for City Hospital:

* **Implement Periodic Data Audits:** Continue using the "Column Quality" and "Data Profiling" features in Power BI to maintain high data standards and prevent "dirty data" from influencing executive decisions.
* **Optimize Resource Allocation:** Use the departmental revenue and volume insights to reallocate staff and medical resources to high-demand periods, reducing wait times and overhead costs.
* **Expand DAX Metrics:** Develop more complex measures, such as "Average Revenue per Patient" and "Year-over-Year Growth," to provide deeper context to the financial figures.
* **Automate Reporting:** Schedule automatic data refreshes to ensure the leadership team is always viewing the most current information during weekly strategy meetings.

## 5. Conclusions
The implementation of the City Hospital Transaction Dashboard marks a significant milestone in the institution's digital transformation. By moving away from intuition-based decisions and adopting a centralized Power BI solution, the hospital has gained the visibility required to optimize its finances and operations. This data-driven approach will not only improve the hospital's bottom line but also enhance its ability to serve the community through more efficient resource management.
