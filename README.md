# NorthStar-Inventory-Intelligence
An inventory and supply chain analytics system featuring inventory reconciliation, data quality controls, financial variance analysis, KPI reporting, and interactive Excel dashboards.


# NorthStar | Inventory & Supply Chain Intelligence System

**Version 0.1 — Excel Analytics Prototype**

## Project Overview

NorthStar is an inventory control and supply chain analytics project designed to transform raw inventory records into actionable business insights.

The system simulates a real-world inventory reconciliation workflow by comparing ERP inventory balances against physical inventory counts, identifying discrepancies, validating product costs, and measuring financial exposure.

## Business Objectives

- Improve inventory visibility and reporting reliability.
- Identify inventory shortages and overages.
- Measure inventory accuracy.
- Quantify financial discrepancies.
- Detect and resolve data quality issues.
- Support management decisions through analytical dashboards.
- Prioritize inventory investigations based on financial exposure.

## Tools & Technical Skills

| Tool / Technique | Application |
|---|---|
| Microsoft Excel | Inventory analysis and reporting |
| XLOOKUP | Product master integration |
| Structured References | Dynamic table-based calculations |
| Advanced IF Functions | Business rules and exception handling |
| COUNTIF / SUMIF | Inventory KPI calculations |
| Data Cleaning | Identifier standardization and duplicate management |
| PivotTables | Multidimensional inventory analysis |
| PivotCharts | Data visualization |
| Slicers | Interactive filtering |
| Dashboard Design | Management reporting |

## System Architecture

Raw Inventory Data → Data Cleaning → Product Master Integration → Cost Validation → Inventory Reconciliation → KPI Reporting → Pivot Analysis → Management Dashboard

## Inventory Performance Summary

The following results are based on the simulated NorthStar inventory dataset.

| Key Performance Indicator | Result |
|---|---:|
| Raw Inventory Records | 7 |
| Approved Inventory Records | 6 |
| ERP Inventory Quantity | 1,150 |
| Physical Inventory Quantity | 1,125 |
| Net Quantity Variance | -25 |
| Inventory Accuracy | 16.67% |
| Shortage Records | 4 |
| Overage Records | 1 |
| Matching Records | 1 |
| Shortage Value | -$2,700 |
| Overage Value | $300 |
| Net Financial Variance | -$2,400 |
| Gross Financial Variance | $3,000 |
| Validated Cost Coverage | 100% |

## Key Business Findings

- Equipment represents 66.67% of total gross financial discrepancies, making it the highest-priority category for investigation.
- The Industrial Scanner has the largest individual financial discrepancy at $1,250.
- Products associated with supplier SUP-003 account for $1,350 in gross financial discrepancies.
- Five of six approved inventory records contain quantity discrepancies.
- Missing source cost information was recovered through product master integration.

## Management Recommendations

- Prioritize cycle counts for high-value inventory discrepancies.
- Investigate receiving, shipping, transfer, return, and adjustment transactions.
- Reconcile physical inventory counts against ERP records.
- Obtain authorization before processing inventory adjustments.
- Monitor inventory accuracy and financial discrepancies regularly.
- Strengthen inventory data quality and preventive controls.

## Workbook Architecture

| Worksheet | Purpose |
|---|---|
| 00_README | Project overview and workbook navigation |
| 01_Raw_Inventory | Source inventory records |
| 02_Product_Master | Product reference information |
| 03_Clean_Inventory | Cleaned and validated inventory records |
| 04_Data_Quality | Data quality monitoring |
| 05_KPI_Summary | Inventory performance indicators |
| 06_Pivot_Analysis | Category and supplier analysis |
| 07_Dashboard | Management reporting dashboard |
| 08_Business_Rules | Business logic and calculation methodology |

## System Limitations

- The dataset is simulated for professional portfolio development.
- Raw inventory records were reconstructed for the training scenario.
- The current implementation covers one warehouse.
- Duplicate verification and record approval require manual intervention.
- Inventory accuracy is measured using exact record-level quantity matches.
- Financial discrepancies represent estimated inventory valuation differences, not confirmed accounting losses.
- Comprehensive exception testing and interactive refresh validation remain in progress.
- NorthStar is an analytical prototype, not a production ERP system.

## Development Roadmap

- [x] Excel inventory reconciliation
- [x] Data cleaning and standardization
- [x] Product master integration
- [x] Inventory KPI calculations
- [x] PivotTable analysis
- [x] Management dashboard
- [ ] Comprehensive validation testing
- [ ] Power Query automation
- [ ] SQL database integration
- [ ] Power BI dashboard
- [ ] Multi-warehouse inventory analysis
- [ ] Inventory optimization and replenishment analytics

## Project Status

**Version 0.1 — Initial Excel Analytics Prototype**

This project is under active development as part of a professional inventory control and supply chain analytics portfolio.

Future versions will expand automation, analytical capabilities, data validation, and reporting functionality.

docs: disclose development methodology and AI assistance
