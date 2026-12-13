# PMO Portfolio & Delivery Dashboard

**Turning project data into operational visibility and better decisions.**

## Project Overview

The PMO Portfolio & Delivery Dashboard is an end-to-end Business Intelligence solution designed to help executives, PMO leaders, and project managers monitor project portfolio health, identify delivery risks, track milestone performance, and evaluate team workload.

The solution transforms structured project management data into actionable insights through SQL Server, Power Query, Power BI, and DAX.

**Important:** Northstar Digital Solutions is a fictional organization. All company names, client records, employee names, project details, financial figures, and operational metrics in this project are entirely synthetic and created for demonstration purposes.

## Business Problem

Managing multiple projects without a unified reporting environment can make it difficult to:

- Monitor project progress and delivery status.
- Identify projects experiencing schedule slippage.
- Detect overdue milestones and tasks.
- Understand employee workload and task distribution.
- Prioritize operational risks and management interventions.

## Solution

I designed an integrated reporting solution that consolidates project, task, milestone, employee, client, and department data into a centralized Power BI reporting environment.

The dashboard provides management with a consistent view of portfolio performance and operational exceptions.

## Dashboard Modules

### 1. Executive Overview
- Total, active, completed, and overdue projects.
- Portfolio progress trends.
- Project status distribution.
- Project-level performance summary.

### 2. Risk Management
- Project risk analysis.
- Average schedule slippage.
- Milestone delivery performance.
- Overdue project and milestone monitoring.
- At-risk project register.

### 3. Task Performance
- Total and completed tasks.
- Overdue task monitoring.
- Task completion and overdue rates.
- Task distribution by employee.
- Overdue tasks by assignee.
- Detailed task register and deadline tracking.

### 4. KPI Glossary
- Standardized business definitions.
- KPI calculation logic.
- Business rules and interpretation guidelines.

## Technical Implementation

| Layer | Technology |
|---|---|
| Database | Microsoft SQL Server |
| Data Preparation | SQL Server & Power Query |
| Data Modeling | Power BI |
| Business Calculations | DAX |
| Reporting & Visualization | Power BI |

### Data Workflow

1. Created a relational SQL Server database.
2. Imported and validated structured source datasets.
3. Used staging tables to handle data type and loading issues.
4. Applied data cleaning and transformation.
5. Built the Power BI data model and relationships.
6. Developed reusable DAX measures.
7. Designed interactive management dashboards.
8. Documented KPI definitions and business rules.

## Key Business Insights

The demonstration portfolio contains:

- 16 projects.
- 80 tasks.
- 48 milestones.
- 10 clients.
- 16 employees.

The report highlights project delivery risks, overdue activities, milestone performance, and team workload.

**Overdue Task Rate:** The reported 84% is calculated using tasks associated with currently open projects only, rather than the entire project portfolio. Its denominator follows the active-project scope defined in the DAX measure.

## Business Value

The solution is designed to support:

- Better portfolio visibility.
- Earlier identification of delivery risks.
- More effective task prioritization.
- Improved workload monitoring.
- Consistent KPI interpretation.
- More informed operational decisions.

## Data Disclaimer

This is a fictional portfolio project developed for learning and professional demonstration.

All datasets and business figures are synthetic. They do not represent actual company performance or confidential client information.

## Dashboard Link in power BI service:

https://app.powerbi.com/view?r=eyJrIjoiMDczMmNmYWMtN2Y1Mi00NGM1LTg1M2QtNDYxMGFmY2VjZjNkIiwidCI6IjJiYjZlNWJjLWMxMDktNDdmYi05NDMzLWMxYzZmNGZhMzNmZiIsImMiOjl9 

## Tools & Technologies

`SQL Server` `Power Query` `Power BI` `DAX` `Business Intelligence` `Data Analytics` `Data Visualization` `Project Management Analytics`

---
<img width="1210" height="876" alt="cover" src="https://github.com/user-attachments/assets/dbd1c87b-e98f-42aa-ae3f-813b2797ed81" />

[PMO dashboard (3).pdf](https://github.com/user-attachments/files/36284164/PMO.dashboard.3.pdf)


[PMO_Portfolio_Delivery_Dashboard_Documentation.docx.pdf](https://github.com/user-attachments/files/36284153/PMO_Portfolio_Delivery_Dashboard_Documentation.docx.pdf)
