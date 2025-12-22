# car_sales_analysis
Business Intelligence project showcasing KPIs, Charts and Report for sales growth and understanding key metrics using Power BI

Car Sales Analysis – Power BI Business Intelligence Project
Project Overview

This project delivers an end-to-end Business Intelligence solution using Power BI to analyze car sales data and enable KPI-driven, data-backed decision-making.
It covers the full analytics lifecycle—from business requirement analysis and data preparation to advanced DAX, time intelligence, and executive reporting.

Business Problem

Sales data was fragmented and reported through static reports, limiting visibility into:

Time-based performance trends

Pricing and volume movement

Regional and dealer-level effectiveness

The objective was to build a scalable, interactive dashboard that converts raw transactional data into actionable business insights.

Dataset Details

Records: 23,906

Columns: 16

Data Domains:

Customer & dealer demographics

Car attributes (company, model, engine, transmission, body style, color)

Sales parameters (price, transaction date)

Technical Work Performed
Data Engineering & ETL

Executed full ETL pipeline using Excel and Power Query

Performed data cleaning, validation, and transformation

Handled data type normalization and relationship modeling

Designed a star-schema data model for optimized reporting

Time Intelligence Implementation

Created a Calendar Table using DAX:

Year, Month, Week, Date hierarchies

Enabled time-based analysis using:

TOTALYTD(), TOTALMTD()

SAMEPERIODLASTYEAR()

Supported YTD, MTD, PYTD, and YoY comparisons across KPIs

KPI & DAX Development

Developed advanced DAX measures for:

YTD / MTD Total Sales

YTD / MTD Average Price

YTD / MTD Cars Sold

YoY Growth and PYTD variance analysis

Implemented conditional logic and calculated measures to support executive-level insights

Data Modeling & Optimization

Built optimized relationships between fact and dimension tables

Ensured performance-efficient calculations through proper filter context management

Applied conditional formatting to highlight trends, variances, and performance gaps

Data Visualization & Reporting

Designed interactive Power BI dashboards with:

Weekly YTD sales trend (line chart)

Sales distribution by body style and color (pie charts)

Regional sales performance using map visuals

Company-wise sales trend in tabular format

Detailed transaction-level drill-through table

Applied UX-focused layout design for executive readability

Business Analysis & Insights

Identified sales seasonality and growth patterns

Analyzed pricing vs volume impact on revenue

Evaluated regional and dealer performance

Derived business requirements and strategic recommendations based on KPI behavior

Tools & Technologies

Power BI

DAX (Time Intelligence, Measures, Calculated Columns)

Power Query (ETL, Data Transformation)

Excel

Business Intelligence & Data Visualization

Business Value Delivered

Centralized, automated sales reporting

Improved pricing and product strategy decisions

Enhanced regional and dealer performance tracking

Shift from static reporting to continuous KPI monitoring

Repository Contents

Power BI Dashboard (.pbix)

Business Problem Statement

Project Report

Executive Presentation (PPT)
