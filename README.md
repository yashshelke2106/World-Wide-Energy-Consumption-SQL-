# World energy consumption in SQL

Eleven questions about how countries produce and use energy, what they emit, and how that relates to their GDP and population. Written for MySQL 8, all in [`energy_analysis.sql`](energy_analysis.sql).

## Questions

| # | Question | How it is answered |
|---|---|---|
| 1 | Which five countries have the highest GDP in the latest year? | Subquery for the latest year |
| 2 | Does each country produce more energy than it uses? | Two CTEs summed to one row per country and year, then joined |
| 3 | Which energy types cause the most emissions? | `GROUP BY` |
| 4 | How much energy does each country produce per person? | Join to population, `NULLIF` against dividing by zero |
| 5 | Who uses the most energy for the size of their economy? | Join to GDP |
| 6 | How do global emissions change from year to year? | `LAG` |
| 7 | What share of global emissions does each country have? | CTE for the yearly total |
| 8 | What are the average GDP, emission and population each year? | Three CTEs with left joins, so a year missing from one table still shows |
| 9 | Who emits the most in the latest year? | CTE for the latest year |
| 10 | Who uses the most energy each year? | `ROW_NUMBER` per year |
| 11 | Who produces the most energy per person each year? | `ROW_NUMBER` per year |

## A mistake worth knowing about

An earlier version of question 2 joined `production` straight to `consumption` on country and year. Both tables can hold several rows for the same country and year, one per type of energy, so each production row was repeated once for every consumption row, and the other way round. Both totals came out too high.

Take a country that produces 30 units from two sources and uses 30 units from three:

| | Production | Consumption | Balance |
|---|---|---|---|
| Joined directly | 90 | 60 | +30 |
| Summed first, then joined | 30 | 30 | 0 |

Question 10 had the same problem, and no longer joins to `production` at all.

## Tables

The queries expect a MySQL database called `energydb2`:

| Table | Columns used |
|---|---|
| `production` | `country`, `year`, `production` |
| `consumption` | `country`, `year`, `consumption` |
| `emission_3` | `country`, `energy_type`, `year`, `emission` |
| `gdp_3` | `Country`, `year`, `Value` |
| `population` | `countries`, `year`, `Value` |

The data itself is not in this repository.
