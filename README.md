# Project 2: Urgent Medical Revenue Analysis

## Overview

**Purpose**  
The goal of this project is to analyze transactional data from Urgent Medical Device, Inc. to determine whether revenue manipulation occurred at the regional level. The primary focus is on fiscal year 2017, a period marked by aggressive sales targets, strong pressure from management, and a known history of accounting fraud within the company.

Using invoice, shipment, sales order, customer, product, and territory data, we analyzed revenue timing, shipping behavior, and end-of-period trends to identify patterns that could indicate premature revenue recognition or other forms of manipulation.

While our analysis revealed several irregular end-of-period patterns that raise concerns about the timing, existence, and completeness of certain transactions, the evidence is not sufficient to conclude manipulation with 100% certainty. However, assuming the audit committee’s concerns are valid, the regional manager whose activity most closely aligns with these red flags is **Anthony Linn, Territory 5 (West), during Q4 of 2017**.

The Tableau dashboards created for this engagement were designed to surface unusual transactional behavior and compare performance across regions throughout the year.

## Context and Motivation

During 2017, regional managers were under heavy pressure to boost sales following weak performance in Q1 and Q2. Management made it clear that continued underperformance could lead to downsizing. Because of this incentive structure, we suspected that if revenue manipulation occurred, it would most likely happen toward the end of the year, particularly in Q3 or Q4.

Special attention was given to November and December, since managers close to missing quarterly or annual targets would have the strongest incentive to adjust revenue timing to meet goals.

## Key Findings (2017)

### End-of-Period Revenue Spike

Daily revenue analysis revealed a major spike on December 31 in Territory 5, totaling $976,760. This value was a clear outlier compared to all other days and territories. The spike occurred on the last day of the fiscal year and on a Sunday, making it highly unusual.

Further analysis showed that Territory 5 was the only region where weekend revenue in December exceeded weekday revenue, raising concerns about the timing of revenue recognition.

### Revenue Recorded Without Shipment

Territory 5 recorded $171,080 of Q4 revenue tied to orders that were not shipped within Q4. No other territory recorded any Q4 revenue without a corresponding shipment date. This suggests potential premature revenue recognition or channel stuffing.

Without this unshipped revenue, Territory 5 would have missed its Q4 revenue target.

### Sudden Increase in Sales Quantity

Sales quantity in Territory 5 increased sharply in Q4:
- October: ~400 units  
- November: ~810 units  
- December: ~1,150 units  

This represented a 120% increase in November and a 61.8% increase in December, which stood out compared to relatively stable trends earlier in the year.

## Conclusion (2017)

Based on the collective evidence, Anthony Linn, regional manager of Territory 5 West, appears most closely associated with potential revenue manipulation during Q4 of 2017. While Q4 seasonality may explain some increase in sales, the magnitude, timing, and shipment inconsistencies raise legitimate concerns.

## Comparison With 2023 Results

A similar analysis was performed using the 2023 Urgent Medical dataset. Unlike 2017, the 2023 data showed no evidence of revenue manipulation. Revenue patterns were consistent across regions, shipments aligned with revenue recognition, and no abnormal end-of-period spikes were observed.

This contrast suggests that improvements in internal controls and accounting systems implemented after 2017 were effective.

## Limitations and Future Work

The analysis is limited by available data. Additional confidence would require:
- Internal communications (emails)
- Customer receipt confirmations
- Validation of sales authenticity
- Clearer revenue recognition policy data
- Evidence of cross-territory customer activity

