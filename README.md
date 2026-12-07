# Resource Planning & Utilization Dashboard

An interactive Power BI dashboard analyzing resource billability, over-allocation, and planned vs. actual hours across projects and departments.

## Dashboard Pages

### 1. Billability
![Billability](screenshots/Billability.png)

### 2. Over-Allocation
![Over-Allocation](screenshots/Over_Allocation.png)

### 3. Planned vs. Actual
![Planned vs. Actual](screenshots/Planned_vs_Actual.png)

Resource Planning and Utilization Dashboard

Project Overview and Problem Statement
Organizations managing multiple projects, teams, and client engagements often struggle to track whether employee capacity is being used effectively. Without centralized visibility, teams can face under-utilization where billable hours remain low, over-allocation where employees are assigned beyond capacity, or schedule drift where actual hours deviate from planned hours. This project delivers an interactive Power BI Resource Planning and Utilization Dashboard built on a star schema data model to give managers clear visibility into workforce allocation, billability, workload balance, and project execution.

Dashboard Pages and Key Focus Areas

Billability
This page tracks overall workforce billability alongside total planned hours and total capacity hours. It helps identify how effectively available capacity converts into billable work across employees, dates, and departments.
Over-Allocation
This page highlights resources whose assigned or utilized hours exceed standard capacity thresholds. It enables managers to spot workload pressure early and redistribute tasks before delivery bottlenecks or employee burnout occur.
Planned vs. Actual
This page compares planned hours against actual hours across projects, departments, and timelines. It surfaces effort variances early so project leads can refine estimates, manage scope, and improve delivery accuracy.
Data Modeling and Analytical Approach
The report is designed using a star schema data model that connects core resource planning and utilization fact tables with dimension tables such as Employee, Date, Department, and Project. Dynamic DAX measures calculate total capacity hours, planned hours, actual hours, billable hours, billability percentage, and variance indicators so all visuals update accurately when filters are applied. Interactive slicers for Date and Department allow users to move smoothly from a high-level organizational summary down to team-level or period-specific insights.

Business Value and Key Outcomes
By bringing capacity, billability, over-allocation, and planned versus actual tracking into one centralized report, the dashboard supports balanced resource allocation, proactive workload management, and more accurate future project forecasting.

Conclusion
The Resource Planning and Utilization Dashboard transforms raw workforce and project tracking data into an actionable management tool. By combining structured data modeling with clear visual storytelling across Billability, Over-Allocation, and Planned vs. Actual views, it empowers teams to make faster, data-driven decisions around capacity planning and operational efficiency.
