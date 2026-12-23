# HR Analytics Dashboard (Power BI)

An interactive, multi-page HR analytics dashboard built using Power BI Desktop. The project explores workforce composition, recruitment, employee turnover, salary distribution, leave patterns, departmental performance and training activities.

The dashboard features custom sidebar navigation, interactive slicers and a consistent visual theme.

> **Note:** All data used in this project is synthetic and was generated for demonstration purposes. It does not represent real employees or an actual company.

## Dashboard Preview

### 1. Summary Dashboard

![HR Summary Dashboard](Screenshots/HR_Summary_Dashboard.png)

### 2. Employees Overview

![HR Employee Overview](Screenshots/HR_Employee_Overview_Dashboard.png)

### 3. Employee Details

![HR Employee Details](Screenshots/HR_Employee_Details_Dashboard.png)

### 4. Department Analysis

![HR Department Dashboard](Screenshots/HR_Department_Dashboard.png)

### 5. Salary Analysis

![HR Salary Analysis](Screenshots/HR_Salary_Analysis_Dashboard.png)

### 6. Training Dashboard

![HR Training Dashboard](Screenshots/HR_Training_Dashboard.png)

## Dashboard Pages

| Page | Description |
|---|---|
| Summary | Headcount, hires, terminations, contract type, gender, age range, leave and workforce breakdowns. |
| Employees Overview | Workforce composition by gender, age, department and contract type, including hires versus terminations. |
| Employee Details | Searchable employee roster with department, position and employment status slicers. |
| Departments | Headcount, turnover rate and performance score by department. |
| Salary Analysis | Total and average salary by department, position, age range and gender. |
| Training | Course completion rate, average score, training hours and overdue courses. |

## Data Model

The project uses three source tables connected through EmployeeID, alongside a calculated Years table.

| Table | Rows | Description |
|---|---:|---|
| employees | 251 | Employee information, including department, position, contract, hire date, termination date, salary and performance score. |
| leave_records | One per employee-year | Sick leave and vacation leave records. |
| training_records | 731 | Employee training courses, completion status, scores, hours and overdue flags. |
| Years | 4 | Calculated table covering 2017–2020, used for year-based filtering. |

### Relationships

- employees[EmployeeID] (1) → leave_records[EmployeeID] (many)
- employees[EmployeeID] (1) → training_records[EmployeeID] (many)
- Years[Year] (1) → leave_records[Year] (many)

## Key DAX Measures

Some of the important DAX measures used in the project include:

### Head Count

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
```

### Hires

```dax
Hires =
VAR yrs = VALUES(Years[Year])
RETURN COUNTROWS(FILTER(employees, YEAR(employees[HireDate]) IN yrs))
```

### Terminations

```dax
Terminations =
VAR yrs = VALUES(Years[Year])
RETURN COUNTROWS(
    FILTER(
        employees,
        NOT ISBLANK(employees[TermDate])
            && YEAR(employees[TermDate]) IN yrs
    )
)
```

### Turnover Rate

```dax
Turnover Rate = DIVIDE([Terminations], [Head Count])
```

### Average Salary

```dax
Avg Salary = DIVIDE([Total Salary], [Head Count])
```

### Training Completion Rate

```dax
Completion Rate =
DIVIDE(
    CALCULATE(
        COUNTROWS(training_records),
        training_records[Status] = "Completed"
    ),
    COUNTROWS(training_records)
)
```

The complete set of DAX measures is available in the Power BI project file.

## Design and Features

- Custom sidebar navigation using native Power BI shapes and the Page Navigator visual.
- Highlighted navigation state for the active dashboard page.
- Consistent card styling with rounded corners and soft shadows.
- Shared colour theme across dashboard pages.
- Interactive year slicer synchronised across relevant pages.
- Employee search and filtering functionality.

## Repository Structure

```text
hr-analytics-dashboard-powerbi/
│
├── HR_Summary_Dashboard.pbix
├── README.md
│
├── Data/
│   ├── employees.csv
│   ├── leave_records.csv
│   └── training_records.csv
│
├── Theme/
│   └── hr_theme.json
│
└── Screenshots/
    ├── HR_Summary_Dashboard.png
    ├── HR_Employee_Overview_Dashboard.png
    ├── HR_Employee_Details_Dashboard.png
    ├── HR_Department_Dashboard.png
    ├── HR_Salary_Analysis_Dashboard.png
    └── HR_Training_Dashboard.png
```

## How to Open

1. Download `HR_Summary_Dashboard.pbix` from this repository.
2. Open the file using Power BI Desktop.
3. If prompted, configure the data sources to point to the CSV files inside the Data folder.
4. Navigate to Home → Transform Data → Data Source Settings to update the source paths if necessary.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX
- CSV
- JSON

## Inspiration and Credits

The visual layout was inspired by an HR dashboard design on Behance. This project recreates the layout using custom synthetic data, an independently developed data model and DAX measures.

## Author

**Excellency Elem**

- LinkedIn: [Connect with me](https://www.linkedin.com/in/excellency-elem-29a0123a4/)
- GitHub: [View my repositories](https://github.com/excellencyelem)
