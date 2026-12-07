# HR Analytics Dashboard (Power BI)

Interactive Power BI dashboard built on 1,470 employee records to analyze employee attrition and find the factors behind it.

![HR Analytics Dashboard](dashboard_preview.png)

## Tools Used
Power BI, Power Query, DAX, Excel

## What I Did
- Cleaned the data in Power Query (removed duplicates, fixed values, created an AttritionCount column)
- Created KPIs: Total Employees, Attrition, Attrition Rate, Avg Age, Avg Salary, Avg Years at Company
- Built charts for attrition by Age Group, Education Field, Salary Slab, Job Role and Years at Company
- Added a Job Role vs Job Satisfaction matrix
- Added Department and Gender slicers for interactive filtering

## Key Insights
- Overall attrition is 237 of 1,470 employees (16.1%)
- Employees aged 18-25 have the highest attrition (35.8%)
- Employees earning under 5k per month have 21.8% attrition
- Overtime employees have 30.5% attrition vs 10.4% without overtime
- Sales Representatives have the highest attrition by job role (39.8%)

## Files
- `HR_dashboard.pbix`: Power BI dashboard file (open with Power BI Desktop)
- `HR_Analytics_clean.csv`: cleaned dataset used in the dashboard
- `dashboard.png`: screenshot of the dashboard
