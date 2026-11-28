# HR Data Analysis Using SQL

## Project Overview

This HR Data Analysis project uses SQL to analyze employee, department, and salary data to answer key workforce and compensation-related questions.

By applying SQL concepts such as **Joins, Aggregate Functions, Subqueries, CTEs, Window Functions, and Filtering**, this project uncovers meaningful insights into employee distribution, departmental strength, payroll costs, salary trends, and hiring patterns.

The objective is to transform raw HR data into actionable insights that support data-driven HR and business decision-making.

## Project Objectives

- Analyze employee distribution across different departments.
- Identify departments with the highest and lowest employee counts.
- Calculate total and average salary expenditure.
- Identify the highest-paid and lowest-paid employees.
- Compare salary distributions across departments.
- Analyze employee hiring patterns and trends.
- Identify top-paid employees within each department.
- Generate insights to support workforce planning and compensation strategies.

## Dataset Description

The project uses HR-related data containing employee, department, and salary information.

**Key entities:**

| Entity | Description |
|---|---|
| Employee | Employee ID, name, department ID, salary, hire date |
| Department | Department ID and department name |
| Salary | Employee compensation information |



## SQL Concepts Used

| SQL Concept | Application |
|---|---|
| SELECT | Retrieve employee and department information |
| WHERE | Filter specific employee records |
| ORDER BY | Sort salary and employee records |
| GROUP BY | Summarize departmental data |
| Aggregate Functions | Calculate SUM, AVG, COUNT, MIN, MAX |
| INNER JOIN | Combine employee and department data |
| LEFT JOIN | Identify departments with or without employees |
| Subqueries | Find employees earning above average salary |
| CTEs | Organize complex SQL queries |
| Window Functions | Rank employees based on salary |
| DENSE_RANK() | Identify top-paid employees in each department |

## Key Business Questions

This project answers the following HR-related questions:

1. What is the total number of employees in the organization?
2. How many employees work in each department?
3. Which department has the highest number of employees?
4. What is the average salary across the organization?
5. Which employees receive the highest salaries?
6. What is the total salary expenditure of the company?
7. Which department has the highest average salary?
8. Who are the top 3 highest-paid employees in each department?
9. Which employees earn more than the company's average salary?
10. Which department has the highest payroll expenditure?
11. How many employees were hired in each year?
12. Which departments have no employees?

## Project Structure
HR-data-analysis/
│
├── HR Data Analysis Questions & Answers.docx
├── HR diagram.png
├── Hr_data_analytics.sql
├── create_hr_schema.sql
├── insert_hr_data.sql
└── README.md



## Key Insights

The analysis aims to identify:

- Departments with the largest workforce.
- Departments contributing the most to payroll expenses.
- Employees receiving the highest compensation.
- Salary differences between departments.
- Employee hiring trends over time.
- Workforce distribution across the organization.


## Tools & Technologies

- **SQL:** Data querying and analysis.
- **PostgreSQL:** Database management system.
- **pgAdmin / SQL Editor:** Writing and executing SQL queries.
- **GitHub:** Project documentation and version control.

## Skills Demonstrated

- Data Extraction
- Data Cleaning and Filtering
- Data Aggregation
- Relational Database Analysis
- SQL Joins
- Subqueries and CTEs
- Window Functions
- Business Problem Solving
- HR Analytics

## Conclusion

This project demonstrates how SQL can be used to convert raw HR data into meaningful business insights.

Through employee, department, and salary analysis, it helps understand workforce distribution, compensation structures, and hiring patterns. These insights can help organizations make informed decisions regarding employee management, salary planning, and resource allocation.

---

**Author:** Krishnakant Yadav

**Project:** HR Data Analysis Using SQL

**Domain:** Human Resources Analytics

**Database:** PostgreSQL
