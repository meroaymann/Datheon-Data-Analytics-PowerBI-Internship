
# Datheon Data Analytics & Power BI Internship

## Superstore Retail Sales Analytics

**Author:** Amira Ayman  
**Organization:** Datheon  
**Program:** Data Analytics & Power BI Internship  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab, Microsoft Power BI, Power Query, DAX, GitHub  
**Project Type:** Data Analytics, Exploratory Data Analysis, Business Intelligence, Data Modeling, and Data Visualization

---

## Internship Overview

This repository contains the projects completed as part of the Datheon Data Analytics & Power BI Internship.

The projects focus on transforming raw retail transaction data into meaningful business insights through data cleaning, exploratory data analysis, statistical analysis, data modeling, and interactive business intelligence reporting.

Both tasks use the Superstore Retail Sales dataset to investigate sales performance, profitability, customer purchasing behavior, product performance, regional trends, and opportunities for business improvement.

The internship projects demonstrate an end-to-end data analytics workflow, starting with raw data preparation and exploratory analysis and progressing to interactive dashboard development and business intelligence reporting.

## Completed Tasks

| Task | Project | Technologies | Status |
| --- | --- | --- | --- |
| Task 1 | Superstore Retail Sales Exploratory Data Analysis | Python, Pandas, NumPy, Matplotlib, Seaborn | Completed |
| Task 2 | Superstore Sales Analytics Power BI Dashboard | Power BI, Power Query, DAX, Star Schema | Completed |

## Dataset Information

**Dataset:** Superstore Retail Sales  
**Source:** [Datheon Superstore Sales Dataset](https://www.datheon.in/datasets/superstore_sales.csv)

The dataset contains historical retail transactions, including order information, customer details, product categories, geographical information, sales, profit, quantity, and discounts.

| Metric | Value |
| --- | ---: |
| Original Records | 10,800 |
| Cleaned Records | 9,994 |
| Removed Incomplete Records | 806 |
| Unique Orders | 5,009 |
| Unique Customers | 793 |
| Analysis Period | 2015–2018 |
| Missing Values After Cleaning | 0 |
| Exact Duplicate Rows After Cleaning | 0 |

## Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Python | Data processing and analysis |
| Pandas | Data cleaning, manipulation, and aggregation |
| NumPy | Numerical calculations and validation |
| Matplotlib | Data visualization |
| Seaborn | Statistical and business visualizations |
| Google Colab | Notebook development and execution |
| Microsoft Power BI Desktop | Interactive dashboard development |
| Power Query | Data preparation and transformation |
| DAX | Business measures and KPI calculations |
| Star Schema | Relational data modeling |
| GitHub | Project documentation and version control |

---

# Task 1: Superstore Retail Sales Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Superstore Retail Sales dataset as part of the Datheon Data Analytics & Power BI Internship.

The analysis explores sales performance, profitability, customer purchasing behavior, seasonal trends, and discount sensitivity to identify meaningful business patterns and opportunities for improvement.

The objective is to transform raw retail transaction data into clear, actionable insights through data cleaning, statistical analysis, and visualizations.

## Project Objectives

- Clean and preprocess the dataset to ensure data quality and consistency.
- Identify and handle missing values, duplicates, and incorrect data types.
- Analyze overall sales, profit, and key business performance indicators.
- Compare revenue and profitability across product categories, regions, and customer segments.
- Investigate monthly sales trends and seasonal patterns.
- Examine the relationship between discount levels and profitability.
- Analyze customer purchase volume, spending, and frequency.
- Identify high-performing and underperforming product subcategories.
- Present executive business findings and recommendations.

## Data Cleaning and Preprocessing

The dataset was cleaned and prepared for analysis using Pandas.

The preprocessing steps included:

- Inspecting dataset structure, data types, and missing values.
- Removing 806 incomplete records.
- Checking for exact duplicate records and duplicate row identifiers.
- Replacing 11 missing postal codes associated with Burlington, Vermont, with `Unknown` rather than assigning unverified values.
- Converting date columns into appropriate datetime formats.
- Creating additional date features for monthly and yearly analysis.
- Validating the cleaned dataset before performing exploratory analysis.

The final cleaned dataset contained 9,994 records with no remaining missing values or exact duplicate rows.

## Exploratory Data Analysis

The project covers the following analytical areas:

1. **Data Cleaning and Quality Assessment:** Inspecting and preparing the dataset.
2. **Overall Business Performance:** Calculating sales, profit, profit margin, order volume, and average order value.
3. **Category Analysis:** Comparing sales and profitability across Technology, Furniture, and Office Supplies.
4. **Regional Analysis:** Evaluating business performance across geographic regions.
5. **Customer Segment Analysis:** Comparing Consumer, Corporate, and Home Office customers.
6. **Monthly Sales Analysis:** Exploring sales trends and seasonal patterns.
7. **Discount Sensitivity:** Investigating the relationship between discounts, profit margins, and loss-making transactions.
8. **Subcategory Analysis:** Identifying the most and least profitable product subcategories.
9. **Top Customer Analysis:** Examining customer spending and profitability.
10. **Purchase Frequency Analysis:** Understanding customer order frequency.
11. **Data Validation:** Checking the consistency of calculated results.

## Key Performance Indicators

| KPI | Result |
| --- | ---: |
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Overall Profit Margin | 12.47% |
| Total Orders | 5,009 |
| Unique Customers | 793 |
| Units Sold | 37,873 |
| Average Order Value | $458.61 |

The business generated approximately **$2.30 million in sales** and **$286.40 thousand in profit**, achieving an overall profit margin of 12.47%.

## Key Business Findings

### 1. Technology Is the Most Profitable Category

Technology generated the highest category revenue at **$836,154.03** and the highest total profit at **$145,454.95**, achieving a profit margin of 17.40%.

Furniture generated $741,999.80 in sales but only $18,451.27 in profit, resulting in a considerably lower margin of 2.49%.

**Business Recommendation:** Prioritize profitable Technology products while investigating pricing, discounting, and cost structures within Furniture.

### 2. The West Region Leads in Sales and Profitability

The West region recorded the highest sales at **$725,457.82** and the highest total profit at **$108,418.45**, with a profit margin of 14.94%.

The Central region generated $501,239.89 in sales but achieved the lowest regional profit margin at 7.92%.

**Business Recommendation:** Investigate the factors associated with stronger profitability in the West and identify opportunities to improve margins in the Central region.

### 3. Consumer Customers Generate the Highest Revenue

The Consumer segment generated **$1,161,401.34 in sales**, making it the largest customer segment by revenue.

However, the Home Office segment achieved the highest profit margin at 14.03%, compared with 13.03% for Corporate and 11.55% for Consumer customers.

**Business Recommendation:** Maintain strong engagement with Consumer customers while exploring profitable growth opportunities in the Home Office segment.

### 4. Sales Exhibit Strong Seasonal Patterns

Sales activity was particularly strong during September, November, and December.

November recorded the highest average monthly sales at **$88,115.27**, followed by December at $81,323.38 and September at $76,912.49.

February recorded the lowest average monthly sales at $14,937.81.

**Business Recommendation:** Use historical seasonal patterns to support inventory planning, marketing campaigns, and operational resource allocation during high-demand periods.

### 5. Higher Discounts Are Associated With Lower Profitability

Transactions without discounts achieved a profit margin of **29.51%**.

At a 20% discount, the aggregate profit margin was 11.82%. At a 30% discount, the margin declined to -10.05%.

All recorded sales lines at discount levels of 50%, 60%, 70%, and 80% generated losses.

**Business Recommendation:** Review discount policies, particularly for discounts of 30% or higher, and evaluate profitability before approving substantial discounts.

These results indicate an observed association between discounts and profitability, not a proven causal relationship.

### 6. Tables and Bookcases Reduce Furniture Profitability

Tables generated **$17,725.48 in losses**, making them the least profitable subcategory.

Bookcases also recorded losses of $3,472.56.

In contrast, Copiers generated the highest total profit among all subcategories at $55,617.82.

**Business Recommendation:** Review the pricing, costs, and discount strategies for Tables and Bookcases while identifying opportunities to strengthen profitable product lines.

### 7. High Customer Revenue Does Not Always Mean High Profit

Sean Miller generated the highest individual customer revenue at **$25,043.05**, but his purchases resulted in a net loss of $1,980.74.

In comparison, Tamara Chand generated $19,052.22 in sales and $8,981.32 in profit.

**Business Recommendation:** Evaluate customer performance using both revenue and profitability rather than relying exclusively on total spending.

### 8. Repeat Purchasing Is Common Among Customers

Customers placed an average of **6.32 orders**, with a median of 6 orders during the analysis period.

Approximately **98.49% of customers placed more than one order**, while only 1.51% placed a single order.

The most common purchase frequency was five orders per customer.

**Business Recommendation:** Investigate repeat purchasing patterns and consider customer engagement strategies based on purchase frequency, spending, and profitability.

This analysis measures repeat purchasing within the dataset and does not establish formal customer retention rates.

## Business Recommendations

Based on the exploratory analysis, the following actions are recommended:

1. **Improve discount management:** Review high-discount transactions and establish profitability checks before approving substantial discounts.
2. **Address underperforming products:** Investigate losses associated with Tables and Bookcases.
3. **Strengthen regional profitability:** Examine opportunities to improve profit margins in the Central region.
4. **Optimize seasonal planning:** Use historical monthly sales patterns to inform inventory, staffing, and marketing decisions.
5. **Focus on profitable customer relationships:** Evaluate customers based on both revenue and profit contributions.
6. **Support profitable product categories:** Explore opportunities to grow high-margin product lines.
7. **Analyze repeat purchasing behavior:** Investigate customer purchasing frequency to support future engagement strategies.

## Data Validation

Final validation checks were performed to confirm the consistency of the analytical results.

The validation confirmed that:

- Total sales matched across category, region, segment, and monthly aggregations.
- Total profit matched across category, region, and segment aggregations.
- The customer analysis included all 793 unique customers.
- The purchase frequency distribution accounted for all 793 customers.
- The cleaned dataset contained no remaining missing values.
- The cleaned dataset contained no exact duplicate rows.

All implemented validation checks passed successfully.

## How to Run Task 1

1. Clone or download this GitHub repository.
2. Open `Datheon_Task1_Superstore_EDA.ipynb` in Google Colab or Jupyter Notebook.
3. Install the required Python libraries if they are not already available.
4. Download the dataset from the source link provided above.
5. Upload the dataset or configure its path as required by the notebook.
6. Execute the notebook cells sequentially to reproduce the analysis and visualizations.

### Required Python Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

## Task 1 Deliverables

- Jupyter Notebook: `Datheon_Task1_Superstore_EDA.ipynb`
- Data cleaning and preprocessing workflow
- Descriptive statistics and business KPIs
- Exploratory analysis and visualizations
- Customer purchase frequency and discount sensitivity analysis
- Eight executive business findings
- Business recommendations
- Final data validation

## Task 1 Limitations

- The analysis is based on historical transactions from 2015 to 2018.
- The findings describe observed patterns and relationships rather than establishing causation.
- Seasonal observations are based on four years of historical data and may not represent future demand.
- Customer purchase frequency does not directly measure customer retention.
- Recommendations should be evaluated further before business implementation.

## Task 1 Conclusion

This project demonstrates how Exploratory Data Analysis can be used to understand retail business performance and identify opportunities for improvement.

The analysis revealed meaningful differences in sales, profitability, customer purchasing behavior, seasonal demand, and discount sensitivity.

Although the business generated more than $2.29 million in revenue, profitability varied significantly across categories, regions, products, and customers.

The findings highlight the importance of evaluating profitability alongside revenue and demonstrate how data-driven insights can support business decision-making.

---

# Task 2: Superstore Sales Analytics Power BI Dashboard

## Project Overview

This project focuses on developing an interactive business intelligence dashboard using Microsoft Power BI to analyze Superstore Retail Sales performance.

Building upon the exploratory data analysis completed in Task 1, the project transforms historical retail transaction data into an interactive reporting solution that enables users to explore business performance across time periods, product categories, customer segments, and geographical regions.

The dashboard combines a structured star schema data model, reusable DAX measures, interactive slicers, KPI cards, and business visualizations to support data-driven decision-making.

The final Power BI report consists of three analytical pages:

1. Executive Overview
2. Product & Profitability Analysis
3. Customer & Regional Analysis

## Project Objectives

- Prepare and transform retail transaction data for business intelligence reporting.
- Develop a structured star schema data model.
- Establish relationships between fact and dimension tables.
- Create reusable DAX measures for business performance indicators.
- Design an interactive, multi-page Power BI report.
- Analyze sales and profitability across categories and subcategories.
- Evaluate customer spending and geographical performance.
- Enable dynamic filtering by year, region, category, and customer segment.
- Identify high-performing and underperforming business areas.
- Validate dashboard calculations and interactive functionality.

## Data Preparation and Transformation

The project builds upon the Superstore dataset analyzed in Task 1.

Power Query and Power BI data modeling were used to organize the data for interactive reporting.

The preparation and modeling workflow included:

- Importing the Superstore Retail Sales dataset.
- Reviewing data types and data quality.
- Preparing transactional and descriptive data.
- Organizing data into fact and dimension tables.
- Creating product and geographical relationship keys.
- Creating a dedicated date dimension for time-based analysis.
- Establishing relationships between tables.
- Hiding unnecessary fields from the report interface.
- Creating a dedicated table for DAX measures.

## Data Modeling: Star Schema

The Power BI data model follows a star schema architecture, with a central fact table connected to four dimension tables.

This structure separates transactional data from descriptive attributes and supports consistent filtering, aggregation, and analytical reporting.

### Data Model Tables

| Table | Type | Purpose |
| --- | --- | --- |
| Fact Orders | Fact Table | Stores retail transaction information, including sales, profit, quantity, discounts, and order details |
| Dim Date | Dimension Table | Supports analysis by year, quarter, month, and date |
| Dim Customer | Dimension Table | Stores customer identifiers, names, and customer segments |
| Dim Product | Dimension Table | Stores product identifiers, names, categories, and subcategories |
| Dim Geography | Dimension Table | Stores country, region, state, and city information |
| _Measures | Measures Table | Organizes reusable DAX calculations and business KPIs |

### Table Relationships

The four dimension tables are connected to the central `Fact Orders` table through one-to-many relationships.

| Dimension Table | Fact Table | Cardinality |
| --- | --- | --- |
| Dim Date | Fact Orders | One-to-Many |
| Dim Customer | Fact Orders | One-to-Many |
| Dim Product | Fact Orders | One-to-Many |
| Dim Geography | Fact Orders | One-to-Many |

The `_Measures` table remains disconnected because it serves as an organizational table for DAX measures rather than storing transactional data.

### Star Schema Data Model

![Star Schema Data Model](screenshots/star_schema.png)

## DAX Measures

A dedicated `_Measures` table was created to organize the business calculations used throughout the report.

The report contains nine DAX measures covering sales, profitability, order volume, customer performance, and discounts.

### Total Sales

```dax
Total Sales =
SUM('Fact Orders'[Sales])
```

Calculates the total sales revenue within the current filter context.

### Total Profit

```dax
Total Profit =
SUM('Fact Orders'[Profit])
```

Calculates the total profit generated by retail transactions.

### Profit Margin %

```dax
Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)
```

Calculates total profit as a percentage of total sales.

### Total Orders

```dax
Total Orders =
DISTINCTCOUNT('Fact Orders'[Order ID])
```

Calculates the number of unique orders rather than counting individual transaction rows.

### Total Customers

```dax
Total Customers =
DISTINCTCOUNT('Fact Orders'[Customer ID])
```

Calculates the number of unique customers within the selected filter context.

### Total Quantity

```dax
Total Quantity =
SUM('Fact Orders'[Quantity])
```

Calculates the total number of units sold.

### Average Order Value

```dax
Average Order Value =
DIVIDE([Total Sales], [Total Orders], 0)
```

Calculates the average sales revenue generated per unique order.

### Sales per Customer

```dax
Sales per Customer =
DIVIDE([Total Sales], [Total Customers], 0)
```

Calculates the average sales revenue generated per unique customer.

### Average Discount

```dax
Average Discount =
AVERAGE('Fact Orders'[Discount])
```

Calculates the average recorded discount across transaction rows.

## Dashboard Key Performance Indicators

| KPI | Result |
| --- | ---: |
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Profit Margin | 12.47% |
| Total Orders | 5,009 |
| Total Customers | 793 |
| Total Quantity | 37,873 |
| Average Order Value | $458.61 |
| Sales per Customer | $2,896.85 |

The dashboard reproduces the headline business performance indicators identified during Task 1.

---

## Dashboard Page 1: Executive Overview

The Executive Overview page provides a high-level summary of overall business performance, enabling users to quickly assess revenue, profitability, customer activity, and sales distribution.

### KPI Cards

- Total Sales
- Total Profit
- Profit Margin %
- Total Orders
- Total Customers

### Visualizations

| Visualization | Purpose |
| --- | --- |
| Sales & Profit Trend | Displays monthly sales and profit trends from 2015 to 2018 |
| Sales by Category | Compares revenue contributions across product categories |
| Sales & Profit by Region | Compares regional sales and profitability |
| Sales by Segment | Displays revenue distribution across customer segments |

### Interactive Filters

- Year
- Region
- Category
- Segment
- Reset Filters button

### Dashboard Preview

![Executive Overview](screenshots/executive_overview.png)

### Key Insights

- The business generated approximately $2.30 million in sales and $286.40 thousand in profit.
- The overall profit margin was 12.47%.
- Technology generated the highest category revenue at approximately $836.15K.
- The West region recorded the highest sales and total profit.
- Consumer customers represented the largest revenue-generating segment.
- Monthly sales and profit fluctuated throughout the analysis period.

---

## Dashboard Page 2: Product & Profitability Analysis

The Product & Profitability Analysis page provides a detailed evaluation of product performance across categories and subcategories.

The page focuses on identifying profitable product lines, loss-making subcategories, and differences between revenue generation and profitability.

### KPI Cards

- Total Sales
- Total Profit
- Profit Margin %
- Total Orders
- Total Quantity

### Visualizations

| Visualization | Purpose |
| --- | --- |
| Sales & Profit by Sub-Category | Compares revenue and profit across product subcategories |
| Profit by Category | Displays the profit contribution of each product category |
| Profit Margin by Category | Compares profitability relative to sales across categories |

### Interactive Filters

- Year
- Region
- Category
- Segment
- Reset Filters button

### Dashboard Preview

![Product and Profitability Analysis](screenshots/product_profitability.png)

### Category Performance

| Category | Total Sales | Total Profit | Profit Margin |
| --- | ---: | ---: | ---: |
| Technology | $836.15K | $145.45K | 17.40% |
| Office Supplies | $719.05K | $122.49K | 17.04% |
| Furniture | $742.00K | $18.45K | 2.49% |

### Key Insights

- Technology generated the highest sales and total profit among all categories.
- Office Supplies achieved a strong profit margin of 17.04%.
- Furniture generated substantial revenue but achieved a profit margin of only 2.49%.
- Tables recorded approximately $17.73K in losses.
- Bookcases recorded approximately $3.47K in losses.
- Copiers generated approximately $55.62K in profit, making them the most profitable subcategory.
- Phones and Chairs generated the highest sales among the product subcategories.

### Business Interpretation

High sales revenue does not necessarily indicate strong profitability.

Furniture demonstrates this relationship clearly, generating approximately $742K in sales while contributing only $18.45K in profit.

The dashboard enables users to investigate these differences dynamically by filtering specific product categories, regions, customer segments, and years.

---

## Dashboard Page 3: Customer & Regional Analysis

The Customer & Regional Analysis page focuses on customer spending behavior, customer segment performance, and geographical profitability.

It enables users to identify high-revenue customers, compare regional performance, and evaluate profit contributions across states.

### KPI Cards

- Total Customers
- Total Sales
- Total Profit
- Average Order Value
- Sales per Customer

### Visualizations

| Visualization | Purpose |
| --- | --- |
| Sales & Profit by Region | Compares revenue and profitability across geographical regions |
| Sales by Customer Segment | Compares revenue across Consumer, Corporate, and Home Office segments |
| Top 10 Customers by Sales | Identifies customers with the highest total sales |
| Profit by State | Displays state-level profitability |

### Interactive Filters

- Year
- Region
- Category
- Segment
- Reset Filters button

### Dashboard Preview

![Customer and Regional Analysis](screenshots/customer_regional_analysis.png)

### Regional Performance

| Region | Approximate Sales | Approximate Profit |
| --- | ---: | ---: |
| West | $725K | $108K |
| East | $679K | $92K |
| Central | $501K | $40K |
| South | $392K | $47K |

### Customer Segment Performance

| Segment | Approximate Sales |
| --- | ---: |
| Consumer | $1.16M |
| Corporate | $706K |
| Home Office | $430K |

### Key Insights

- The West region generated the highest sales and total profit.
- The Central region generated more sales than the South but achieved lower total profit.
- Consumer customers represented the largest revenue-generating segment.
- California generated approximately $76.4K in profit.
- New York generated approximately $74.0K in profit.
- Sean Miller generated the highest individual customer revenue at approximately $25K.
- The average order value was $458.61.
- Average sales per customer reached $2,896.85.

### Business Interpretation

Regional sales performance should be evaluated alongside profitability rather than revenue alone.

Customer revenue rankings also provide a useful starting point for further customer profitability analysis, particularly when combined with the findings from Task 1.

---

## Dashboard Design and User Experience

The report was designed with a consistent visual identity across all three pages.

### Design Features

- Consistent navy-blue dashboard headers.
- Clean white KPI cards and visualization containers.
- Light background for improved readability.
- Blue color scheme for sales measures.
- Green color scheme for profit measures.
- Consistent category colors across relevant visualizations.
- Clear chart titles and descriptive subtitles.
- Currency formatting for monetary values.
- Percentage formatting for profit margins.
- Thousands separators for order counts, customer counts, and quantities.
- Consistent placement of interactive slicers.
- Structured layouts separating KPIs, filters, and analytical visualizations.

The design prioritizes readability, consistency, and ease of interpretation.

## Interactive Dashboard Features

### Dynamic Slicers

Each dashboard page includes four interactive slicers:

| Slicer | Function |
| --- | --- |
| Year | Filters business performance by selected year |
| Region | Filters transactions by geographical region |
| Category | Filters transactions by product category |
| Segment | Filters transactions by customer segment |

The KPI cards and visualizations dynamically update according to the selected filters.

### Reset Filters Functionality

A dedicated Reset Filters button was implemented on each dashboard page using Power BI bookmarks and button actions.

The functionality allows users to restore the default unfiltered dashboard view after exploring specific business areas.

### Dynamic KPI Calculations

DAX measures respond to the current filter context, allowing users to analyze sales, profit, profit margin, order volume, and customer performance dynamically.

### Interactive Visualizations

The report supports interactive exploration through slicers, visual selections, and tooltips.

The Top 10 Customers by Sales visualization also responds to the selected filters, enabling customer rankings to be explored within different business contexts.

## Dashboard Validation and Testing

Validation was performed to check the consistency of business calculations and the functionality of interactive report elements.

### KPI Validation

The headline dashboard KPIs were compared with the results obtained during Task 1.

| KPI | Task 1 EDA | Task 2 Power BI |
| --- | ---: | ---: |
| Total Sales | $2,297,200.86 | $2.30M |
| Total Profit | $286,397.02 | $286.40K |
| Profit Margin | 12.47% | 12.47% |
| Total Orders | 5,009 | 5,009 |
| Total Customers | 793 | 793 |
| Total Quantity | 37,873 | 37,873 |
| Average Order Value | $458.61 | $458.61 |

The displayed Power BI results were consistent with the Task 1 analysis at the displayed level of precision.

### Interactive Filter Testing

The report was tested using different filter selections across all three pages.

#### Test 1: Executive Overview

**Selected Filter:** Year = 2018

| KPI | Filtered Result |
| --- | ---: |
| Total Sales | $733.2K |
| Total Profit | $93.44K |
| Profit Margin | 12.74% |
| Total Orders | 1,687 |
| Total Customers | 693 |

The dashboard updated to display the selected year's performance.

The Reset Filters button successfully restored the original unfiltered results.

#### Test 2: Product & Profitability Analysis

**Selected Filter:** Category = Furniture

| KPI | Filtered Result |
| --- | ---: |
| Total Sales | $742.00K |
| Total Profit | $18.45K |
| Profit Margin | 2.49% |
| Total Orders | 1,764 |
| Total Quantity | 8,028 |

The visualizations updated to display Furniture and its associated product subcategories.

The Reset Filters button successfully restored the original unfiltered results.

#### Test 3: Customer & Regional Analysis

**Selected Filter:** Region = West

| KPI | Filtered Result |
| --- | ---: |
| Total Customers | 686 |
| Total Sales | $725.46K |
| Total Profit | $108.42K |
| Average Order Value | $450.32 |
| Sales per Customer | $1,057.52 |

The dashboard updated its regional performance, customer segment distribution, customer rankings, and state profitability.

The Reset Filters button successfully restored the original unfiltered results.

### Validation Summary

| Validation Check | Status |
| --- | --- |
| Headline KPI Consistency with Task 1 | Passed |
| Executive Overview Year Filter | Passed |
| Product Category Filter | Passed |
| Customer and Regional Filter | Passed |
| Executive Overview Reset Filters | Passed |
| Product & Profitability Reset Filters | Passed |
| Customer & Regional Reset Filters | Passed |

## Business Recommendations

Based on the Power BI dashboard and the exploratory analysis conducted in Task 1, the following business recommendations are proposed:

1. **Improve Furniture profitability:** Investigate pricing, discount policies, and cost structures associated with low-margin Furniture products.

2. **Address loss-making subcategories:** Review the business strategies associated with Tables and Bookcases.

3. **Support profitable product lines:** Explore growth opportunities within Technology and Office Supplies.

4. **Improve regional performance:** Investigate the factors contributing to lower profitability in the Central region.

5. **Strengthen customer analysis:** Evaluate customers based on both sales revenue and profitability.

6. **Support seasonal business planning:** Use historical sales trends to inform inventory planning, marketing activities, and operational decisions.

7. **Monitor business performance:** Use interactive dashboards to track KPIs and investigate changes across products, customers, regions, and time periods.

## How to Run Task 2

1. Clone or download this GitHub repository.
2. Install Microsoft Power BI Desktop if it is not already installed.
3. Open `Superstore Sales Analytics.pbix`.
4. Navigate between the three report pages using the page tabs.
5. Use the Year, Region, Category, and Segment slicers to explore business performance.
6. Use the Reset Filters button to restore the default dashboard view.
7. Open Model view to inspect the star schema and table relationships.
8. Explore the `_Measures` table to review the DAX calculations.

If the original data source needs to be refreshed, update the dataset path in Power BI to match its location on your local machine.

### Software Requirements

- Microsoft Power BI Desktop

Download Power BI Desktop from the official Microsoft website:

[Microsoft Power BI Desktop](https://www.microsoft.com/en-us/download/details.aspx?id=58494)

## Task 2 Deliverables

- Power BI Report: `Superstore Sales Analytics.pbix`
- Structured star schema data model
- Central fact table and four dimension tables
- Dedicated DAX measures table
- Nine reusable DAX measures
- Three interactive dashboard pages
- Dynamic KPI cards and visualizations
- Interactive slicers
- Reset Filters functionality
- Dashboard screenshots
- Business insights and recommendations
- Dashboard validation and testing

## Task 2 Limitations

- The dashboard analyzes historical retail transactions from 2015 to 2018.
- The report provides descriptive business intelligence rather than predictive forecasting.
- Historical trends may not represent future business performance.
- The report does not establish causal relationships between business variables.
- Customer rankings based on sales do not necessarily represent customer profitability.
- Business recommendations require further investigation before implementation.

## Task 2 Conclusion

This project demonstrates how Microsoft Power BI can transform retail transaction data into an interactive business intelligence reporting solution.

By combining a structured star schema, reusable DAX measures, interactive filters, and business visualizations, the report enables users to explore sales, profitability, product performance, customer behavior, and geographical trends.

The dashboard highlights important differences between revenue and profitability and provides a structured approach to identifying business opportunities and underperforming areas.

The project also demonstrates how exploratory data analysis can be extended into interactive business intelligence reporting to support data-driven decision-making.

---

# Overall Internship Outcomes

The two projects demonstrate a complete data analytics and business intelligence workflow, covering the process from raw data preparation to interactive business reporting.

## End-to-End Analytics Workflow

```text
Raw Superstore Retail Sales Dataset
                |
                v
Data Cleaning and Preprocessing
                |
                v
Exploratory Data Analysis
                |
                v
Statistical and Business Insights
                |
                v
Power BI Data Preparation
                |
                v
Star Schema Data Modeling
                |
                v
DAX Measures and KPI Development
                |
                v
Interactive Dashboard Development
                |
                v
Validation and Business Recommendations
```

## Skills Demonstrated

### Data Analytics

- Data cleaning and preprocessing
- Missing value handling
- Data quality assessment
- Exploratory data analysis
- Descriptive statistics
- Data aggregation
- Customer behavior analysis
- Sales and profitability analysis
- Discount sensitivity analysis
- Seasonal trend analysis
- Business insight generation
- Data validation

### Business Intelligence

- Microsoft Power BI Desktop
- Power Query
- Data transformation
- Star schema data modeling
- Fact and dimension tables
- Table relationships
- DAX measures
- KPI development
- Interactive dashboard design
- Slicers and filter context
- Bookmarks and button actions
- Dynamic business reporting
- Dashboard validation

### Professional Skills

- Analytical thinking
- Business problem-solving
- Attention to data quality
- Data storytelling
- Technical documentation
- Business communication
- Data-driven decision-making

## Repository Structure

```text
Datheon_Data_Analytics_&_Power_BI_Internship/
|
|-- README.md
|-- Datheon_Task1_Superstore_EDA.ipynb
|-- Superstore Sales Analytics.pbix
|
|-- screenshots/
|   |-- executive_overview.png
|   |-- product_profitability.png
|   |-- customer_regional_analysis.png
|   |-- star_schema.png
```

## References and Resources

- [Datheon Superstore Retail Sales Dataset](https://www.datheon.in/datasets/superstore_sales.csv)
- [Python Documentation](https://docs.python.org/3/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [NumPy Documentation](https://numpy.org/doc/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)
- [Seaborn Documentation](https://seaborn.pydata.org/)
- [Google Colab](https://colab.research.google.com/)
- [Microsoft Power BI Documentation](https://learn.microsoft.com/en-us/power-bi/)
- [Microsoft Power Query Documentation](https://learn.microsoft.com/en-us/power-query/)
- [Microsoft DAX Documentation](https://learn.microsoft.com/en-us/dax/)
- [Microsoft Power BI Star Schema Guidance](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)

## Final Conclusion

The Datheon Data Analytics & Power BI Internship projects demonstrate the application of Python-based data analytics and Microsoft Power BI to solve retail business analysis problems.

Task 1 focused on understanding the dataset, identifying meaningful business patterns, and developing actionable recommendations through exploratory data analysis.

Task 2 extended these findings into a structured, interactive business intelligence report that allows users to dynamically explore business performance across multiple analytical dimensions.

Together, the projects demonstrate how data cleaning, exploratory analysis, data modeling, business calculations, visualization, and interactive reporting can be combined to transform raw data into meaningful business insights.

---

## Author

**Amira Ayman**

**Program:** Datheon Data Analytics & Power BI Internship

**Completed Projects:**

- Task 1: Superstore Retail Sales Exploratory Data Analysis
- Task 2: Superstore Sales Analytics Power BI Dashboard

**Developed by Amira Ayman | 2026**
