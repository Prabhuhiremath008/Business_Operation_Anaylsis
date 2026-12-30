# Business Operations & Supply Chain Performance Analysis

Analysis of 10,000 shipment records to find problems in delivery performance, supplier quality, inventory and cost, with recommended actions.

## Contents
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Method](#method)
- [Key results](#key-results)
- [Findings](#findings)
- [Recommendations](#recommendations)
- [Repository files](#repository-files)
- [Tools](#tools)
- [Known limitations](#known-limitations)

## Objectives
1. Measure delivery performance against promised timelines.
2. Compare carriers, suppliers and warehouses.
3. Assess inventory holding cost and stock-out risk.
4. Review defect and return rates by product category.
5. Track monthly spend and service levels.

## Dataset
10,000 records covering January 2025 to December 2026.

| Group | Columns |
|---|---|
| Identifiers | ShipmentID, OrderID, ProductID |
| Parties and product | Category, Warehouse, Supplier, Carrier |
| Delivery | OrderDate, ShipDate, DeliveryDate, PromisedDays, ActualDays, OnTime, Priority |
| Inventory | UnitsShipped, StockOnHand, ReorderLevel, SupplierLeadTimeDays |
| Cost and production | ShippingCost, HoldingCost, ProductionHours |
| Quality | DefectiveUnits, InspectionResult, ReturnReason |

### Derived columns
| Column | Meaning |
|---|---|
| DeliveryDelay | ActualDays - PromisedDays |
| CalculatedTransitDays | DeliveryDate - ShipDate |
| DefectRate | DefectiveUnits / UnitsShipped x 100 |
| InventoryGap | StockOnHand - ReorderLevel |
| InventoryRisk | Flag for stock-out risk |
| TotalRecordedCost | ShippingCost + HoldingCost |
| ShippingCostPerUnit | ShippingCost / UnitsShipped |
| OrderMonth, OrderQuarter | Period of the order date |
| DeliveryPerformance | Early, On Time or Delayed |

## Method
1. Check missing values in each column.
2. Clean the data and add the derived columns.
3. Calculate KPIs.
4. Summarise by carrier, warehouse, supplier, category and month.
5. Chart the results and write recommendations.

## Key results
| Metric | Value |
|---|---|
| Orders processed | 9,900 |
| Units shipped | 40,025 |
| On-time or early delivery | 64.24% |
| Delayed delivery | 35.76% |
| Average delivery time | 7.91 days |
| Average supplier lead time | 9.12 days |
| Records below reorder level | 14.54% |
| Customer return rate | 8.14% |
| Total shipping spend | $1,597,715.07 |
| Total inventory holding cost | $9,871,582.37 |

## Findings
- **Delivery:** 35.76% of shipments missed the promised window.
- **Cost:** holding cost is about six times shipping spend.
- **Inventory:** 14.54% of records are below the reorder level.
- **Production:** production hours and units shipped show almost no correlation (0.01).
- **Data quality:** duplicate names distort carrier, supplier and warehouse comparisons.

## Recommendations
| Problem | Action | Priority |
|---|---|---|
| Supplier quality failures | Pre-shipment quality checks; pause high-risk suppliers | High |
| Late deliveries | Shift volume to stronger carriers; improve warehouse flow | High |
| Stock-out risk | Set reorder triggers based on supplier lead time | High |
| High holding cost | Move slow-moving lines to just-in-time | Medium |
| Duplicate data | Validate input fields at entry | Medium |

## Repository files
| File | Description |
|---|---|
| `Cleaned_Operations_Data.csv` | Cleaned dataset with derived columns |
| `Operations_Data_Analysis.xlsx` | Raw data, cleaned data and summary sheets |
| `Operations_Data_Analysis_Report.pdf` | Written report |
| `Operations_Charts/` | Chart images (PNG) |

## Tools
Python (pandas, Matplotlib, Seaborn) and Excel.

## Known limitations
- Defective units (43,354) exceed units shipped (40,025), giving a 108.32% defect rate. Treat quality results as unverified.
- Some carrier, supplier and warehouse names are misspelled, duplicated or blank.
- Some dates appear to be incorrectly parsed, which may affect monthly trends.
- December 2026 spend is unusually low and may reflect incomplete data.
