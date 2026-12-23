# HR Analytics Dashboard (Power BI)

An interactive, multi-page HR dashboard built in Power BI Desktop. It covers headcount, hiring and turnover, salary, leave and training, with a custom sidebar navigation and a year slicer.

> **Note:** All data in this project is **synthetic**. It was generated for demonstration purposes and does not describe real people or a real company.

![Summary page](screenshots/01_summary.png)

## Pages

| Page | What it shows |
|---|---|
| **Summary** | Head count, hires, terminations, contract type, gender, age range, leave by year, position and department breakdowns |
| **Employees Overview** | Workforce makeup by gender, age and department/contract type, plus hires vs terminations by year |
| **Employee Details** | Searchable employee roster with department, position and status slicers |
| **Departments** | Head count, turnover rate and performance score by department |
| **Salary Analysis** | Total and average salary by department, position, age range and gender |
| **Training** | Course completion rate, average score, hours, overdue courses |

## Data model

Three source tables joined by `EmployeeID`, plus a year table for the slicer.

| Table | Rows | Description |
|---|---|---|
| `employees` | 251 | One row per employee (department, position, contract, hire/termination date, salary, performance score) |
| `leave_records` | one per employee-year | Sick and vacation leave days |
| `training_records` | 731 | Courses assigned to employees, with status, score, hours and overdue flag |
| `Years` | 4 | Calculated table (2017-2020) that drives the year slicer |

Relationships:

- `employees[EmployeeID]` (1) → `leave_records[EmployeeID]` (many)
- `employees[EmployeeID]` (1) → `training_records[EmployeeID]` (many)
- `Years[Year]` (1) → `leave_records[Year]` (many)

## Key DAX measures

```dax
Head Count =
VAR EndDate = DATE(MAX(Years[Year]), 12, 31)
RETURN
COUNTROWS(
    FILTER(
        employees,
        employees[HireDate] <= EndDate
            && (ISBLANK(employees[TermDate]) || employees[TermDate] > EndDate)
    )
)

Hires =
VAR yrs = VALUES(Years[Year])
RETURN COUNTROWS(FILTER(employees, YEAR(employees[HireDate]) IN yrs))

Terminations =
VAR yrs = VALUES(Years[Year])
RETURN COUNTROWS(
    FILTER(employees, NOT ISBLANK(employees[TermDate]) && YEAR(employees[TermDate]) IN yrs)
)

Turnover Rate = DIVIDE([Terminations], [Head Count])

Avg Salary = DIVIDE([Total Salary], [Head Count])

Completion Rate =
DIVIDE(
    CALCULATE(COUNTROWS(training_records), training_records[Status] = "Completed"),
    COUNTROWS(training_records)
)
```

The full set of measures is in the Power BI file.

## Design notes

- Native Power BI shapes and the **Page navigator** visual for the sidebar, with a highlighted state for the active page
- Consistent card styling: rounded corners, soft shadow, shared colour theme
- Year slicer synced across pages where it applies

## Repository contents

```
├── HR_Summary_Dashboard.pbix
├── data/
│   ├── employees.csv
│   ├── leave_records.csv
│   └── training_records.csv
└── screenshots/
```

## How to open

1. Download `HR_Summary_Dashboard.pbix`
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. If prompted, point the data sources to the CSV files in the `data` folder (Home > Transform data > Data source settings)

## Inspiration and credits

The visual layout was inspired by an HR dashboard design on Behance. This project rebuilds the layout from scratch with my own synthetic data, data model and DAX.

## Author

**Excellency Elem** · [LinkedIn](https://www.linkedin.com/in/excellency-elem-29a0123a4/) · [Portfolio](https://github.com/excellencyelem)
