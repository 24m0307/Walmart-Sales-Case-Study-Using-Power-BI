# Walmart-Sales-Case-Study-Using-Power-BI
I've read through the research paper "Walmart's Sales Data Analysis - A Big Data Analytics Perspective" by Singh et al. (2017). Here's a comprehensive summary of the document:
Overview
This is a conference paper that analyzes Walmart's sales data using big data analytics tools to understand business drivers and predict departmental performance under various scenarios.
Key Research Objectives

Analyze Walmart's sales data to determine business drivers
Predict which departments are affected by different factors (temperature, fuel price, holidays)
Understand their impact on sales across different store locations
Use big data technologies to gain insights into consumer behavior

Dataset Details

Scope: 45 Walmart stores across geographically diverse locations
Departments: 99 departments per store
Time Period: 3 years of weekly sales data (2010-2012)
Data Points: 421,571 tuples total
Factors Analyzed: Temperature, fuel price, unemployment rate, holidays

Technology Stack

Primary Framework: Apache Spark with Scala and Python APIs
Storage: Hadoop Distributed File System (HDFS)
Development Tools: IntelliJ IDEA, iPython Notebook
Visualization: Pandas library for graphing
Data Processing: Spark SQL, MapReduce functions

Key Findings
Seasonal Sales Patterns

Q1 (Jan-Mar): Low/decreasing sales across all stores
Q2 (Apr-Jun): Sales increase significantly
Q3 (Jul-Sep): Declining sales values
Q4 (Oct-Dec): Sales spike as year-end approaches

Fuel Price Impact

Optimal sales range: $2.90-$3.80 per gallon
Sales range from ~$500K to $4M in this price range
Higher fuel prices ($3.90-$4.50) show sales up to $25M but likely due to other factors

Temperature Effects

Optimal temperature range: 21°F to 60°F
Sales range from ~$100K to $4M in moderate temperatures
Extreme temperatures (very hot or cold) reduce sales performance

Technical Contributions

Demonstrated Spark's superior performance over Hadoop MapReduce (100x faster)
Used machine learning regression models for sales forecasting
Implemented in-memory computing for faster data processing
Created visual representations for business insights

Business Implications

Resource Planning: Better allocation of staff and inventory based on seasonal patterns
Geographic Strategy: Understanding location-specific factors affecting sales
Predictive Analytics: Using historical data to forecast future sales trends
Competitive Advantage: Data-driven decision making for market positioning

Methodology Strengths

Used industry-standard big data tools
Comprehensive multi-factor analysis
Visual data representation for actionable insights
Scalable approach applicable to other retailers

This research provides valuable insights for retail analytics and demonstrates practical applications of big data technologies in understanding consumer behavior and optimizing business operations.
