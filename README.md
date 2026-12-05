# DataCo Global Sales and Delivery Performance AnalysisAnalysis period: 1 January 2015 – 31 January 2018
![Header_Image](0.png)


## Executive Summary

This analysis examines 180,519 sales records from DataCo Global, covering the period from 1 January 2015 to 31 January 2018. The records represent 65,752 distinct orders and 20,652 customers. Total recorded sales were $36,784,735.01, while total order profit was $3,966,902.97. The Fan Shop department generated the highest sales, followed by Apparel and Golf. Western Europe and Central America were the leading sales regions. Delivery performance requires attention: 54.83% of records were marked as having a late-delivery risk, and average actual shipment time was 3.50 days compared with an expected 2.93 days. The business should investigate the causes of delivery delays, review shipping performance across regions and shipping methods, and maintain the availability of products in its strongest departments.

## Business Context
DataCo Global needs a clear understanding of its sales performance and delivery operations. The business must know which departments, product categories and regions contribute most to sales, while also identifying problems that may affect the delivery of customer orders. Reviewing sales and delivery information together can help management make better decisions about stock, regional operations and customer service.

 ## Objectives
- To measure the business's total sales, order profit, number of orders and number of customers.
- To identify the departments and product categories that contribute the most sales
- To compare sales performance across regions and over time.To examine delivery status, late-delivery risk and shipment duration.
- To recommend actions that can improve business performance and delivery operations.


## Data Overview
The analysis used the DataCo Global.xlsx workbook supplied for this project. The worksheet contains 180,519 rows and 50 columns. Each row represents a sales record at order-item level. The dataset includes sales, order profit, product and department details, customer information, order dates, geographic regions, shipping methods and delivery status. The order dates range from 1 January 2015 to 31 January 2018.The workbook contains 65,752 distinct orders and 20,652 distinct customers. The 2018 records cover January only, so the 2018 total is not a complete-year figure.

   ## Key Findings
   - Total recorded sales were $36,784,735.01 and total order profit was $3,966,902.97.
   - The Fan Shop department had the highest sales, at $17,113,870.94. 
  - Apparel and Golf were the next highest.
   - Fishing was the highest-selling product category, with sales of $6,929,653.69. Cleats and Camping & Hiking followed.
   - Western Europe recorded the highest regional sales, at $5,894,380.77, followed by Central America.54.83% of records were marked as having a late-delivery risk.
   - Average actual shipment time was 3.50 days, compared with an expected average of 2.93 days.
   - The 2018 data covers January only and should not be compared with complete years as though it were a full-year result.

     ##Dashboard
     ![Image](1.png)
     ![image](2.png)

## Data Cleaning and Transformation
The workbook was checked before analysis. The following checks and preparation steps were carried out for this report:
- The dataset size was confirmed as 180,519 rows and 50 columns.
- The FactSales ID field was checked for repeated values; 0 repeated IDs were found.
- The order date field was converted into a date format so that records could be grouped by year and month.
- Sales and order profit were grouped by department, product category and region.
- Delivery status and late-delivery-risk values were reviewed to understand the delivery outcomes.The report does not claim that undocumented changes were made to the source data.

  ## Detailed Findings and Analysis
### Sales and Profit
The business recorded $36,784,735.01 in sales and $3,966,902.97 in order profit during the period covered by the dataset. The order profit total is approximately 10.78% of recorded sales. This provides a general view of profitability based on the fields supplied in the workbook.
### Sales by Department and Product Category
Fan Shop was the strongest department by sales, generating $17,113,870.94. Apparel and Golf followed. At product-category level, Fishing recorded the highest sales, followed by Cleats and Camping & Hiking. These results show which areas contribute most to the business's recorded sales.
### Sales by Region
Western Europe recorded the highest sales, followed by Central America and South America. Northern Europe and Southern Europe completed the five leading regions. These results can help management understand where sales are strongest and where regional planning deserves attention.
### Sales Over Time
The yearly sales figures show changes in recorded sales across the years covered by the dataset. The 2018 figure represents January only. It must therefore be treated as a partial-year result and not as evidence of a full-year decline.
### Delivery Performance
The dataset contains 98,977 records with a delivery status of Late delivery, 41,592 with Advance shipping, 32,196 with Shipping on time and 7,754 with Shipping canceled. In addition, 54.83% of records have a late-delivery-risk value of 1. Average actual shipment time is longer than the average expected shipment time. These results make delivery performance an important area for further review.

## Recommendations
Investigate the reasons for late deliveries and identify the routes, regions and shipping methods with the greatest problems.
Compare actual and expected shipment times regularly and review delivery estimates where the evidence shows repeated delays.
Maintain adequate stock and fulfilment capacity for the Fan Shop department because it contributes the highest sales.Use regional sales results to support stock planning and operational decisions in the strongest markets.

## Tools Used
I made use of power query for data cleaning, DAX for measures and Power Bi for analysis.

## Conclusion
The analysis shows that DataCo Global recorded $36,784,735.01 in sales and $3,966,902.97 in order profit during the period covered by the dataset. Fan Shop was the leading department, while Western Europe and Central America were the strongest regions by sales. Delivery performance is an important concern because a high share of records was flagged for late-delivery risk and actual shipment time exceeded expected shipment time. Addressing delivery issues while supporting the strongest departments and markets can help the business improve its operations.
