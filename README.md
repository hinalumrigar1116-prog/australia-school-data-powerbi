# Australian School Data Analysis (Power BI, 2009–2018)

Ten-year **Power BI** analytics project combining **30 annual CSV files** (2009–2018) covering Australian schools, teaching/administrative staff, and student enrollments across all 8 states/territories and 3 school sectors (**Government**, **Catholic**, and **Independent**).

## Project Highlights (2018 Snapshot)

| Metric | 2009 | 2018 | 10-Year Change |
| :--- | ---: | ---: | ---: |
| **Total Schools** | 9,529 | 9,477 | -0.5% |
| **Total Staff (FTE)** | 438,076 | 542,465 | +23.8% |
| **Students (Full-Time Equivalent)** | —* | 3,888,554 | — |
| **States / Territories** | 8 | 8 | — |
| **School Sectors** | 3 | 3 | Government, Catholic, Independent |

*\*See `PROJECT_REPORT.pdf` for important note on filtering `Full-time/part-time status` to avoid double-counting FTE and headcount rows in the student files.*

## Repository Structure

```text
├── School Data/
│   ├── Schools/
│   │   ├── 2009_schools.csv ... 2018_schools.csv   # Annual school counts (96 rows/yr)
│   │   └── Dashboard (School).pbix                 # Power BI report file
│   ├── Staff/
│   │   └── 2009_staff.csv ... 2018_staff.csv       # Annual staff figures (480 rows/yr)
│   └── Students/
│       └── 2009_students.csv ... 2018_students.csv # Annual student figures (576 rows/yr)
├── PROJECT_REPORT.pdf                              # Detailed analytical project report
└── README.md                                       # Project overview and usage guide
```

## Datasets Summary

| Dataset Folder | Files | Total Rows | Key Columns |
| :--- | :---: | ---: | :--- |
| `Schools/` | 10 CSVs (2009–2018) | 960 | `State/territory`, `School sector`, `School level`, `Schools` |
| `Staff/` | 10 CSVs (2009–2018) | 4,800 | `State/Territory`, `Sector`, `Sex`, `School Level`, `Function`, `Staff` |
| `Students/` | 10 CSVs (2009–2018) | 5,760 | `Full-time/part-time status`, `State/territory`, `School sector`, `Sex`, `School level`, `Indigenous status`, `Students` |

## How to Use

1. Clone or download this repository.
2. Open `School Data/Schools/Dashboard (School).pbix` in **Power BI Desktop**.
3. If loading the CSV folders fresh in Power Query, use **Get Data → Folder** on each subfolder (`Schools`, `Staff`, `Students`), extract the 4-digit year from the filename, and filter `Full-time/part-time status` appropriately before summing `Students`.
4. See `PROJECT_REPORT.pdf` for year-by-year trends and sector breakdowns.

## Tools & Technologies

- Microsoft Power BI Desktop & Power Query (Folder-based multi-file ingestion)
- Structured CSV Time-Series Data (2009–2018)
