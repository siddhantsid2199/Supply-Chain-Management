# Supply Chain Analytics Dashboard

## Project Overview
This project features a comprehensive **Supply Chain Analytics Dashboard** designed to transform complex supply chain data into actionable insights. The dashboard focuses on optimizing operations, improving inventory management, ensuring timely order fulfillment, and enhancing supplier performance.

## Dashboard Preview
![Supply Overview](images/supply_overview.png)

## Key Dashboard Modules

### 1. Supply Overview
*   **Focus**: Monitoring vendor performance and procurement efficiency.
*   **Key Metrics**: Total Volume, OTIF (On-Time In-Full) Rate, and Vendor Reliability.
*   **Visuals**: Breakdown of revenue by product and geographic distribution of orders.

### 2. Manufacture & QC
*   **Focus**: Tracking production efficiency and quality control.
*   **Key Metrics**: Production Volume, Defect Rate, and Manufacturing Lead Time.
*   **Visuals**: Correlation analysis between production volume and defect rates to identify quality bottlenecks.

### 3. Inventory & Logistics
*   **Focus**: Optimizing stock levels and transportation costs.
*   **Key Metrics**: Stock Health Index, Carrier Performance, and Shipping Costs per Unit.
*   **Analysis**: Identification of critical vs. optimal stock levels to prevent stockouts while minimizing holding costs.

### 4. Sales & Customers
*   **Focus**: Understanding market demand and financial performance.
*   **Key Metrics**: Total Revenue, Profit Margin, and Average Product Price.
*   **Visuals**: Customer demographic analysis (Gender, Location) and sales trends by product category.

## Key Metrics & Formulas

The dashboard utilizes several advanced metrics to drive operational excellence:

*   **Order Fulfillment Rate (OTIF)**:
    *   *On-Time*: Shipping Time ≤ Lead Time.
    *   *In-Full*: Order Quantity ≤ Stock Level.
*   **Production Efficiency Rate**: `Actual Production Volume / Target Volume`
*   **Stock Health Index**: `Products Available / Stock Levels`
*   **Critical Stock**: `Daily Demand * Lead Time`
*   **Optimal Stock**: `Critical Stock + (1.65 * Standard Deviation of Demand)` (based on a 95% service level).

## Business Value
*   **Inventory Optimization**: Reducing excess stock while preventing shortages.
*   **Supplier Performance**: Data-driven evaluation of vendor reliability and lead times.
*   **Cost Reduction**: Analyzing shipping costs and carrier performance to optimize logistics.
*   **Strategic Growth**: Identifying best-selling products and high-value customer segments.

## Dashboard Gallery

| Supply Overview | Manufacture & QC |
| :---: | :---: |
| ![Supply Overview](images/supply_overview.png) | ![Manufacture & QC](images/manufacture_qc.png) |

| Inventory & Logistics | Sales & Customers |
| :---: | :---: |
| ![Inventory & Logistics](images/inventory_logistics.png) | ![Sales & Customers](images/sales_customers.png) |

---
*Developed for Supply Chain Optimization and Data-Driven Decision Making.*
