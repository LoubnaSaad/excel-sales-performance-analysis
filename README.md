![Sales Performance Analysis banner with key figures](assets/banner.svg)

[![Tools](assets/btn-tools.svg)](#tools) [![Sheets](assets/btn-sheets.svg)](#analysis-sheets) [![Key numbers](assets/btn-numbers.svg)](#key-numbers) [![Data notes](assets/btn-notes.svg)](#data-notes)

**Which products, sales reps and outlets drive sales for a consumer-goods distributor, and how is the business performing against its target?** This Excel workbook answers those questions with a Power Query pipeline, a data model, DAX measures and PivotTable reports.

---

## Tools

![From Power Query through the data model and DAX to PivotTables](assets/tools.svg)

| Tool | What it was used for |
|---|---|
| **Power Query** | Cleaning, combining and shaping the source tables |
| **Data Model** | Linking the tables so that one set of measures works across sales, customers, products, reps and warehouses |
| **DAX** | Measures for growth, same-period comparisons, month, quarter and season totals, rankings and target achievement |
| **PivotTables** | The five analysis sheets, with filters and conditional formatting |

## Analysis sheets

![The five analysis sheets](assets/sheets.svg)

## Key numbers

Orders from **5,166 outlets** served by **12 sales reps** and a catalogue of 50 products in 3 categories.

| Metric | Value |
|---|---:|
| Total sales | 64.9M |
| Sales target | 60M (**108%** achieved) |
| Orders | 26,462 |
| Average sales per order | 2,452 |
| Detergent share of sales | 82% (Soap 17%, Shower gel 1%) |
| Weekday vs. weekend sales | 51.4M vs. 13.5M |
| Sales from high and very high demand products | 88% |
| Visits logged | 65,535 |

![Bar chart of total sales by outlet class](assets/outlets.svg)

Twelve outlets (the "very high" and "high" groups) generate about 16.5% of sales, while 4,872 "very low" outlets generate about a third.

## Data notes

- The data covers **five months** (January 2020 and October 2020 to January 2021), so year-over-year growth measures compare unequal periods and should not be read as real growth.
- Two totals differ slightly across sheets (64.88M and 64.92M), which points to a reconciliation step that is still open.
- The workbook contains outlet and sales-rep names, so it is not published here. Only aggregate figures are shown.

## Next steps

- Compare the same months across years, and show growth only where both periods exist
- Reconcile the two sales totals in the data model
- Rebuild the report as a Power BI dashboard

**Author:** Loubna Saad · [GitHub](https://github.com/LoubnaSaad) · [LinkedIn](https://linkedin.com/in/loubna-saad-b9bba4279)
