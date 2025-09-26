\# COVID-19 Data Exploration Project



This project explores COVID-19 data to analyze trends in cases, deaths, population impact, and vaccination progress across countries and continents. The analysis is done using SQL, with a focus on joins, CTEs, temporary tables, window functions, aggregate functions, views, and data type conversions.



\## Skills Used

\- SQL Joins

\- Common Table Expressions (CTEs)

\- Temporary Tables

\- Window Functions

\- Aggregate Functions

\- Creating Views

\- Data Type Conversion



\## Project Structure

\- \*\*COVID Portfolio Project - Data Exploration.sql\*\*: Main SQL script containing all queries.

\- \*\*README.md\*\*: Project description and documentation.

\- \*\*data/\*\* (optional): Folder to store CSV/Excel datasets.



\## Key Queries and Analysis



1\. \*\*Initial Data Exploration\*\*

&nbsp;  ```sql

&nbsp;  SELECT \*

&nbsp;  FROM PortfolioProject..CovidDeaths

&nbsp;  WHERE continent IS NOT NULL

&nbsp;  ORDER BY 3, 4;



