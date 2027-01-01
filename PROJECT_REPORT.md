# Project Report: Australian School Data Analysis (2009–2018)

## 1. Executive Summary

This project consolidates **30 annual CSV datasets** spanning **2009–2018** across **8 Australian states and territories** and **3 education sectors** (Government, Catholic, and Independent) for Power BI trend analysis.

Over the decade, total school counts remained stable (**9,529 in 2009 → 9,477 in 2018**, -0.5%), while total staff grew substantially (**438,076 → 542,465**, **+23.8%**). In 2018, total full-time equivalent (FTE) student enrollment reached **3,888,554**.

## 2. Objectives

- Practice multi-file folder ingestion and schema standardization in **Power Query** (combining 10 yearly CSVs per entity).
- Track 10-year trends in schools, staffing, and student enrollment.
- Compare distribution across sectors (**Government**, **Catholic**, **Independent**), states/territories, school levels, gender, and Indigenous status.

## 3. Data Inventory & Quality Notes

- **Schools (960 total rows):** `State/territory`, `School sector`, `School level`, `Schools`
- **Staff (4,800 total rows):** `State/Territory`, `Sector`, `Sex`, `School Level`, `Function`, `Staff`
- **Students (5,760 total rows):** `Full-time/part-time status`, `State/territory`, `School sector`, `Sex`, `School level`, `Indigenous status`, `Students`
- **Geographic Coverage:** Australian Capital Territory, New South Wales, Northern Territory, Queensland, South Australia, Tasmania, Victoria, Western Australia.

> **Important Data Modeling Note:** The `Students` CSVs contain three status categories in the same table—in 2018, `Full-time equivalent` (**3,888,553.9**), `Full-time students` (**3,882,777.0**), and `Part-time students` (**11,057.0**). Always filter `Full-time/part-time status` in Power BI visuals/DAX measures so FTE and headcount rows are not double-counted.

Also note minor header casing differences across tables (e.g., `State/territory` vs. `State/Territory` and `School sector` vs. `Sector`) that should be standardized during Power Query transformation.

## 4. Ten-Year Trends (2009–2018)

### Annual Totals

| Year | Total Schools | Total Staff | Student Table Sum* |
| :---: | ---: | ---: | ---: |
| 2009 | 9,529 | 438,076 | 6,957,189 |
| 2010 | 9,468 | 446,762 | 7,008,442 |
| 2011 | 9,435 | 455,449 | 7,071,328 |
| 2012 | 9,427 | 467,038 | 7,166,739 |
| 2013 | 9,393 | 475,126 | 7,278,958 |
| 2014 | 9,389 | 482,536 | 7,376,450 |
| 2015 | 9,404 | 496,175 | 7,489,815 |
| 2016 | 9,414 | 513,195 | 7,584,642 |
| 2017 | 9,444 | 527,468 | 7,689,474 |
| 2018 | 9,477 | 542,465 | 7,782,388 |

*\*Raw sum across all three `Full-time/part-time status` rows (FTE + Full-time + Part-time combined); 2018 FTE alone = **3,888,554**.*

### 2018 Breakdown by School Sector

| Sector | Schools | % of Schools | Staff | % of Staff |
| :--- | ---: | ---: | ---: | ---: |
| Government | 6,646 | 70.1% | 340,873 | 62.8% |
| Catholic | 1,753 | 18.5% | 99,996 | 18.4% |
| Independent | 1,078 | 11.4% | 101,596 | 18.7% |
| **Total** | **9,477** | **100.0%** | **542,465** | **100.0%** |

## 5. Key Insights

1. **Staff Growth Outpaced School Count:** School count dipped slightly from 2009 to 2014 before recovering to 9,477 in 2018, while staffing expanded steadily every single year (+104,389 staff, **+23.8%** over 10 years).
2. **Sector Staffing Intensity:** Independent schools represent **11.4% of schools** yet employ **18.7% of total staff**—nearly matching Catholic schools' total workforce (99,996 vs. 101,596).
3. **Government Sector Dominance:** Government schools account for **70.1% of schools** and **62.8% of total staff** nationally.
4. **Steady Enrollment Growth:** Across all 10 years, enrollment rose consistently year over year (+11.9% growth in combined reported rows from 2009 to 2018).

## 6. Recommended Next Steps for Dashboard Enhancement

- Expand `Dashboard (School).pbix` (currently containing a starter line chart page) with dedicated pages for **Schools Overview**, **Staffing & Student-to-Staff Ratio**, and **Student Demographics (Indigenous & Gender)** using a shared dimension model (`Year`, `State`, `Sector`, `School Level`).
- Add explicit DAX measures filtering `Full-time/part-time status = "Full-time equivalent"` for accurate FTE enrollment and staff-ratio calculations.

## 7. Deliverables

- `School Data/Schools/Dashboard (School).pbix` — Power BI report file
- 30 structured CSV files across `Schools/`, `Staff/`, and `Students/` (2009–2018)
- `README.md` — Repository overview and usage notes
