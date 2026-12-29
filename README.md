# Brightfen Foods - Supply Chain and OTIF Analytics
An end-to-end Power BI project analyzing supply chain performance, order fulfillment, OTIF, and customer delivery service.

## 1. Project Overview

This is an end-to-end Power BI project focused on supply
chain performance and order fulfillment analysis.

Brightfen Foods produces dairy products, snacks, and
drinks. The company delivers products to 36 shops across
Pune, Nashik, and Nagpur in India.

The company plans to expand into three more cities.
However, some customers are not satisfied with the current
delivery service because their orders are delivered late
or some products are missing.

The warehouse reports a volume fill rate of 96%, but
customers report a much lower service level.

The main goal of this project is to understand the
difference between warehouse performance and customer
experience, identify delivery problems, and provide
business recommendations before the company expands.

## 2. Business Questions

This project focuses on the following business questions:

- Why is the warehouse reporting a high volume fill rate
  while customers are unhappy?
- What percentage of orders are delivered on time and
  in full?
- Which shops are performing below their service targets?
- Which retailers and product categories have more
  delivery problems?
- Are delivery failures mainly caused by late deliveries
  or insufficient delivered quantities?
- When did the delivery problems start?
- What should the company improve before expanding into
  more cities?

## 3. Tools and Technologies

- Power BI Desktop
- Power Query (M)
- DAX
- Data Modeling
- Star Schema
- CSV Files
- ETL and Data Validation

## 4. Data Sources

The project contains six monthly order files covering
March to August 2026.

| Source File | Description |
|-------------|-------------|
| order_lines_2026-03.csv | March order records |
| order_lines_2026-04.csv | April order records |
| order_lines_2026-05.csv | May order records |
| order_lines_2026-06.csv | June order records |
| order_lines_2026-07.csv | July order records |
| order_lines_2026-08.csv | August order records |
| customers.csv | Customer and shop information |
| products.csv | Product and category information |
| targets.csv | Customer service targets |

The source files contain order-level and product-level
information, including ordered quantities, delivered
quantities, and delivery dates.

## 5. Data Extraction and ETL

I used Power Query to build a reusable data preparation
process for combining multiple monthly CSV files.

### Folder-Based Data Extraction

Instead of importing each monthly file separately,
I used the Folder Connector to combine the six monthly
order files into one table.

- Created a folder path parameter.
- Imported all monthly order files from the same folder.
- Combined the files into a single staging query.
- Applied reusable data transformation steps.
- Added source file information for data auditing.
- Disabled loading for intermediate staging queries.

This approach makes it easier to include new monthly
files without manually creating a new query.

## 6. Data Cleaning and Data Quality

The source data contained several data quality problems
that needed to be handled before building the report.

### Schema Validation

The monthly CSV files were exported by different people,
so the file structure was not always consistent.

I checked:

- Column names
- Column order
- Missing or additional columns
- Data types
- Date formats

I standardized the data structure so that all monthly
files could be combined correctly.

### Cross-File Duplicate Removal

Some order records appeared in more than one monthly
file because overlapping records were exported again.

I used a composite business key to identify duplicate
order lines:

    order_id + product_id

I removed duplicate records based on this key instead
of using only the order ID.

This is important because one order can contain
multiple products.

### Missing Delivery Information

Some order lines had no delivered quantity or delivery
date because they were never delivered.

I kept these records in the final data model because
they represent actual delivery failures.

Removing these records would make the customer service
performance appear better than it really was.

### Over-Delivered Orders

Some order lines had a delivered quantity greater than
the ordered quantity.

I identified these records during data validation and
handled them appropriately in the KPI calculations
to avoid overstating fulfillment performance.

## 7. Data Validation

After cleaning and transforming the source data,
I performed several validation checks.

| Validation Metric | Result |
|-------------------|-------:|
| Total Raw Order Lines | 64,120 |
| Final Order Lines | 62,687 |
| Removed Duplicate Lines | 1,433 |
| Distinct Orders | 30,000 |
| Never Delivered Lines | 583 |
| Over-Delivered Lines | 1,627 |
| Total Shops | 36 |

I also created a data quality control table to compare
record counts before and after data transformation.

The validation process helped me make sure that
important order records were not accidentally removed.

## 8. Data Modeling

I designed a dimensional data model using the cleaned
order line data and related dimension tables.

### Fact Table

| Fact Table | Description |
|------------|-------------|
| Fact Order Lines | Ordered quantities, delivered quantities, and delivery information |

### Dimension Tables

| Dimension | Description |
|-----------|-------------|
| Dim Customer | Customer, retailer, shop, and city information |
| Dim Product | Product and product category information |
| Dim Date | Date information for time-based analysis |

Customer service targets were associated with individual
shops to support OTIF target comparisons.

I used one-to-many relationships and single-direction
filtering where appropriate.

I also made sure that different shops belonging to the
same retailer were treated as separate customer locations.

This allowed me to analyze performance at both the
retailer level and the individual shop level.

## 9. DAX Measures and Business KPIs

I created DAX measures to analyze order fulfillment and
delivery service performance.

### Volume Fill Rate

Measures the percentage of ordered product units that
were successfully fulfilled.

Volume Fill Rate =
Fulfilled Quantity / Ordered Quantity

Fulfilled quantity should not give additional credit
for quantities delivered above the ordered amount.

### In Full

An order is considered in full when every required
order line has been delivered in sufficient quantity.

If only one product in an order is missing, the complete
order does not meet the in-full requirement.

### On Time

An order is considered on time when its delivery
meets the required delivery date.

Orders that were never delivered are not considered
successful on-time deliveries.

### OTIF (On Time In Full)

OTIF measures the percentage of complete orders that
are delivered both on time and in full.

OTIF Rate = OTIF Orders / Total Orders

Both conditions must be satisfied for the complete
order to be counted as successful.

### OTIF Target and Gap

I compared the actual OTIF rate with the service target
for each shop.

OTIF Gap = Actual OTIF Rate - Target OTIF Rate

This measure helps identify shops that are not receiving
the expected delivery service.

### Other Supporting Measures

- Total Orders
- Total Order Lines
- Ordered Quantity
- Delivered Quantity
- Late Delivery Performance
- Short Delivery Performance
- Monthly OTIF Performance

## 10. Order-Level vs. Line-Level Analysis

One of the most important parts of this project was
understanding the difference between order-level and
line-level calculations.

For example, a customer orders 100 units in total,
but only receives 96 units.

The volume fill rate is 96%.

However, if some required products are missing, the
complete order may fail the in-full requirement.

This means a company can have a high volume fill rate
but a low OTIF rate.

I also needed to consider how product category filters
affect order-level calculations.

A filter on one product category may change which
order lines are included in the calculation.

Therefore, it is important to clearly define whether
a measure evaluates the selected product lines or
the complete order.

## 11. Dashboard Development

I developed an interactive Power BI report to help
management understand delivery performance.

### Overall Performance

This section focuses on the difference between warehouse
performance and customer service performance.

The main indicators include:

- Volume Fill Rate
- In-Full Rate
- On-Time Rate
- OTIF Rate
- Warehouse vs. Customer Performance

### Customer Performance

This section compares delivery service across different
retailers and individual shops.

The analysis includes:

- Actual OTIF vs. Target OTIF
- OTIF Gap by Shop
- Customer Service Performance
- Delivery Performance by City

### Root Cause and Trend Analysis

This section helps identify the main reasons for
delivery failures.

The analysis includes:

- Late Delivery Performance by Retailer
- Short Delivery Performance by Product Category
- Monthly OTIF Trends
- Changes in Delivery Performance Over Time

The report helps management identify which customers
need attention and which operational problems should
be addressed first.

## 12. Key Findings

The warehouse's reported 96% volume fill rate does not
necessarily mean that 96% of customer orders were
successfully completed.

Volume fill rate measures product quantities, while
OTIF measures complete orders.

Even a small missing quantity can cause an entire
order to fail the in-full requirement.

The analysis also shows why undelivered orders should
remain in the data model, since excluding them would
overstate customer service performance.

## 13. Business Recommendations

Based on the analysis, I recommend the following
improvements before expanding into new cities:

- Monitor OTIF together with volume fill rate.
- Identify shops with the largest negative OTIF gaps.
- Investigate late deliveries and quantity shortages
  separately.
- Improve monthly data export standards.
- Continue monitoring customer service performance
  over time.
- Address the main delivery problems before increasing
  the size of the distribution network.

## 14. Key Skills Demonstrated

Through this project, I practiced the following skills:

- Folder-based data ingestion
- ETL pipeline development
- Schema validation
- Cross-file duplicate removal
- Composite business keys
- Data quality auditing
- Parameterized Power Query
- Dimensional data modeling
- Star schema design
- Row-level and order-level calculations
- Advanced DAX measures
- Filter context
- Business KPI development
- Root cause analysis
- Interactive Power BI reporting

## 15. Conclusion

This project helped me understand that different business
metrics can provide different views of the same data.

The warehouse may report a high fulfillment rate
based on the number of delivered units, while customers
may still receive incomplete or late orders.

By combining multiple data files, building a reliable
data model, and creating appropriate DAX measures,
I was able to analyze customer service performance
from different business perspectives.

This project also helped me improve my understanding
of data quality, ETL development, data modeling, and
supply chain analytics.

## 16. Author

Yushan (Susan) Mu
