# Revenue Auditing and Forensic Data Analysis

## Overview

**Purpose**  
The goal of this project is to analyze transactional data from Urgent Medical Device, Inc. to determine whether revenue manipulation occurred at the regional level. The primary focus is on fiscal year 2017, a period marked by aggressive sales targets, strong pressure from management, and a known history of accounting fraud within the company.

Using invoice, shipment, sales order, customer, product, and territory data, we analyzed revenue timing, shipping behavior, and end-of-period trends to identify patterns that could indicate premature revenue recognition or other forms of manipulation.

While our analysis revealed several irregular end-of-period patterns that raise concerns about the timing, existence, and completeness of certain transactions, the evidence is not sufficient to conclude manipulation with 100% certainty. However, assuming the audit committee’s concerns are valid, the regional manager whose activity most closely aligns with these red flags is **Anthony Linn, Territory 5 (West), during Q4 of 2017**.

The Tableau dashboards created for this engagement were designed to surface unusual transactional behavior and compare performance across regions throughout the year.

---

## Tableau Visualizations

- **2017 Revenue Manipulation Story:**  
  https://public.tableau.com/views/2017AuditCheck/RevenueManipulation2017Story?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

- **2023 Revenue Analysis Story**  
  https://public.tableau.com/views/2023AuditCheck/RevenueManipulationAuditNewPolicies2023Story?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

---
## Data Preparation & Tools

The analysis began with preprocessing six relational, multi-year datasets using Alteryx. This process involved validating joins across sales orders, invoices, shipments, customers, products, and sales territories, as well as confirming revenue logic across more than 14,000 transactions. Ensuring accuracy and consistency at this stage was critical to preventing false positives when identifying potential revenue manipulation.

Following data preparation, audit and market analytics were performed to evaluate regional performance, customer credit exposure, and period-end risk. The validated data was then used to build Tableau dashboards and a multi-page story that visualized revenue trends, anomalies, and performance metrics in a clear, executive-ready format to support decision-making.

---
## Context and Motivation

During 2017, regional managers were under heavy pressure to boost sales following weak performance in Q1 and Q2. Management made it clear that continued underperformance could lead to downsizing, meaning potential job loss. Because of this incentive structure, we suspected that if revenue manipulation occurred, it would most likely happen toward the end of the year, particularly in Q3 or Q4.

Special attention was given to November and December, since managers close to missing quarterly or annual targets would have the strongest incentive to adjust revenue timing to make results appear stronger.

---

## Key Findings (2017)

### End-of-Period Revenue Spike

Daily revenue analysis revealed a major spike on December 31 in Territory 5, totaling **$976,760**. This value was a clear outlier compared to all other days and territories. The spike occurred on the last day of the fiscal year and on a Sunday, making it highly unusual.

Further analysis showed that Territory 5 was the only region where weekend revenue in December exceeded weekday revenue, raising concerns about the timing and legitimacy of revenue recognition.

### Revenue Recorded Without Shipment

Territory 5 recorded **$171,080** of Q4 revenue tied to orders that were not shipped within Q4. No other territory recorded any Q4 revenue without a corresponding shipment date. This suggests possible premature revenue recognition or channel stuffing.

Without this unshipped revenue, Territory 5 would have missed its Q4 revenue target, which further increases suspicion around the timing of these transactions.

### Sudden Increase in Sales Quantity

Sales quantity in Territory 5 increased sharply in Q4:
- October: ~400 units  
- November: ~810 units  
- December: ~1,150 units  

This represents a **120% increase in November** and a **61.8% increase in December**. These jumps stand out compared to the relatively stable sales patterns observed earlier in the year.

---

## Conclusion (2017)

Based on the collective evidence, **Anthony Linn, regional manager of Territory 5 West, appears most closely associated with potential revenue manipulation during Q4 of 2017**. While Q4 seasonality may explain some increase in sales, the magnitude of the revenue spike, the presence of revenue recorded without shipment, and the timing of these transactions raise legitimate concerns.

That said, the evidence is not sufficient to conclude manipulation with absolute certainty, especially given that medical device companies often experience stronger sales at year-end due to insurance and budgeting cycles.

---

## Comparison With 2023 Results

A similar analysis was performed using the 2023 Urgent Medical dataset to determine whether the same revenue manipulation patterns observed in 2017 were still present. Unlike 2017, the 2023 data shows **no evidence of revenue manipulation**.

There are no signs of channel stuffing used to meet the 2023 annual revenue goal. No territory records invoices past December 24, and there is no large end-of-year spike in revenue, unlike what was observed at the very end of December in 2017.

Additionally, there is no revenue recorded without a corresponding ship date within Q4 of 2023. All invoices properly align with shipment records, indicating that revenue was recognized only when goods were shipped.

Credit risk testing further supports this conclusion. After checking customer payment and receipt data, every customer shows a **$0 balance due** by the end of 2023. This indicates that no customers exceeded their credit limits and that revenue was not inflated through unpaid or questionable sales.

Sales quantity trends also remain consistent across all territories. There are no outliers or unexplained increases, and no abnormal December spike in any region. Unlike the 2017 dataset, the 2023 data reflects steady, explainable growth.

Taken together, these results suggest that improved internal controls, more realistic sales targets, and stronger accounting practices were effective in preventing revenue manipulation in 2023. Based on all tests performed, **no revenue manipulation was identified in the 2023 dataset**.

---

## Limitations and Future Work

This analysis is limited by the scope of available data. Additional confidence would require:
- Internal communications such as emails indicating pressure to inflate revenue
- Customer receipt or delivery confirmation data
- Validation of sales authenticity
- More detailed revenue recognition policy documentation
- Evidence of cross-territory customer or distributor activity
