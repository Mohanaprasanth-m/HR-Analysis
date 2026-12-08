HR Analytics Dashboard
Project Overview
An interactive HR Analytics dashboard built in Microsoft Power BI to provide a high-level view of workforce size, employee status, age, hiring trends, department distribution, and work location.
The dashboard is designed to help HR teams explore workforce composition and identify patterns that may support people-related decisions.
Dashboard Preview
![HR Analytics Dashboard](Screenshots/HR_Dashboard.png)
> Add your final dashboard screenshot to the `Screenshots` folder and name it `HR_Dashboard.png`. Update the image path above if you use a different filename.
Dashboard Features
KPI Cards
Total Employees: 22K
Active Employees: 19K
Terminated Employees: 3K
Average Age: 38.43
These are the rounded/displayed values visible in the dashboard. Exact values may differ from the underlying dataset.
Interactive Filters
Gender
Department
Location
Use the slicers to filter the dashboard and explore workforce information for selected groups.
Visualisations
Hiring Trend Over Time – a line chart showing the hiring trend across the years displayed (2000–2020).
Employees by Department – a horizontal bar chart comparing employee counts across departments.
Employee Distribution by Work Mode – a doughnut chart showing the displayed split between Headquarters and Remote:
Headquarters: 16.72K (75.25%)
Remote: 5.5K (24.75%)
Tools Used
Microsoft Power BI – data modelling, DAX measures, slicers and visualisations.
Power Query – include this if it was used for data cleaning or transformation.
Microsoft Excel / CSV – include the actual source format used for the dataset.
Suggested Repository Structure
```text
HR-ANALYTICS-DASHBOARD/
├── Dashboard/
│   └── HR_Analytics_Dashboard.pbix
├── Dataset/
│   └── HR_Analytics.csv
├── Screenshots/
│   └── HR_Dashboard.png
├── README.md
├── DAX_Measures.md
├── Data_Dictionary.md
└── Insights.md
```
Only include the dataset if you have permission to share it. Do not upload confidential, personal, or client-identifiable employee information.
How to Use
Download the `.pbix` file from the `Dashboard` folder.
Open it in Power BI Desktop.
If Power BI asks for the source data, connect it to the permitted dataset location and update the source path.
Refresh the data if appropriate.
Use the Gender, Department and Location slicers to explore the report.
Notes and Limitations
The dashboard screenshot supports the KPIs and categories documented here; it does not expose the underlying dataset schema or exact DAX definitions.
The DAX examples in `DAX_Measures.md` are templates. Replace table and column names with the names in your actual Power BI model and validate the results.
The department chart contains more categories than can be comfortably shown at once in the screenshot; use the visual's scroll bar to view the remaining departments.
The displayed figures are rounded. Do not interpret them as exact source totals.
Future Improvements
Add a dedicated employee demographics page.
Add attrition rate and employee tenure analysis if the required fields are available.
Add drill-through pages for department-level analysis.
Add tooltips and clear definitions for each KPI.
Validate all KPI totals against the source dataset.
Author
Mohanaprasanth M
