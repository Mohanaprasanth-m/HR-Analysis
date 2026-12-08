# DAX Measures – HR Analytics Dashboard

> **Important:** The DAX below is a template based on the dashboard KPIs. The actual Power BI model and dataset were not inspected. Confirm the table and column names, status values, and business definitions in your PBIX before using these measures.

## 1. Total Employees

```DAX
Total Employees =
DISTINCTCOUNT(Employees[EmployeeID])
```

Counts unique employees in the dataset.

## 2. Active Employees

```DAX
Active Employees =
CALCULATE(
    [Total Employees],
    Employees[Status] = "Active"
)
```

Counts employees whose status is recorded as Active. Confirm the exact status value in the source data.

## 3. Terminated Employees

```DAX
Terminated Employees =
CALCULATE(
    [Total Employees],
    Employees[Status] = "Terminated"
)
```

Counts employees whose status is recorded as Terminated. This is a count, not an attrition rate.

## 4. Average Age

```DAX
Average Age =
AVERAGE(Employees[Age])
```

Calculates the average age of employees with a valid age value.

## 5. Employee Count

```DAX
Employee Count =
[Total Employees]
```

Reusable count measure for department, location, gender, and other employee breakdowns.

## 6. Employees by Location

```DAX
Employees by Location =
[Total Employees]
```

Use this measure in location or work-mode visuals. The visual's Location field provides the category context.

## 7. Hires

```DAX
Hires =
DISTINCTCOUNT(Employees[EmployeeID])
```

Use with a HireDate-based axis to show employees by hire date. This assumes each employee has one hire date. If your model has a separate hiring-events table, use the appropriate event-count measure instead.

## Model validation checklist

- Replace `Employees` with the actual table name if different.
- Replace `EmployeeID`, `Status`, `Age`, and `HireDate` with the actual column names.
- Confirm the exact status labels used for active and terminated employees.
- Confirm whether the dashboard counts employees, records, or distinct employee IDs.
- Check date relationships and aggregation settings for the hiring trend.
- Compare each measure with a manual source-data calculation before publishing.
