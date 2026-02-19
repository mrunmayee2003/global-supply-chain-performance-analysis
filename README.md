# Global Supply Chain Performance Analysis

## Overview

This project presents an end-to-end Power BI analysis of delivery performance and financial risk exposure using the DataCo Global Supply Chain dataset (~180,000 order-item records).

The objective was to identify operational inefficiencies, evaluate shipping tier performance, quantify revenue exposure due to delivery delays, and provide strategic optimization recommendations.

---

## Business Problem

Delivery delays impact customer satisfaction, operational efficiency, and revenue performance.

This analysis answers:

- What percentage of orders are delivered late?
- Are delays minor SLA misalignments or severe operational failures?
- Which shipping modes carry the highest risk?
- Which product categories expose the most revenue to delay?
- What percentage of total revenue is at risk?

---

## Data Modeling Approach

A Star Schema architecture was implemented in Power BI:

- **Fact Table:** Order-item level shipment data
- **Dimension Tables:** Product, Customer, Shipping Mode, Date
- One-to-many relationships
- Active and inactive date relationships using `USERELATIONSHIP`
- Severity-based delay segmentation (1-day, 2-day, 3+ day)

This structure ensured accurate aggregation and scalable multi-dimensional analysis.

---

## Key Findings

- 54.8% of orders are delivered late.
- Average delay = 0.56 days (minor on average, but frequent).
- First Class shows highest late %, driven by 1-day SLA misalignment.
- Standard Class exhibits highest severe (3+ day) delays, indicating operational bottlenecks.
- ~8% of total revenue is exposed to severe delivery delays.
- Fishing category represents highest financial exposure.
- Golf category shows structural SLA mismatch in premium tiers.

---

## Tools Used

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Star Schema Data Modeling

---

## Strategic Recommendations

1. Recalibrate premium shipping SLAs to reflect realistic fulfillment timelines.
2. Optimize Standard Class operational workflows to reduce severe delays.
3. Monitor high-exposure product categories (e.g., Fishing).
4. Implement severity-based delay tracking dashboards for proactive risk mitigation.

---

If report is not viewable on github, please download the file.
