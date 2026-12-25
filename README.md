# Supply Chain Sales and Inventory Analytics

## Overview

Hello! Welcome to my Supply Chain Analysis project repository. Here, I'll walk you through how sales, stock and inventory tell different parts of the supply chain story, as this project brings them together to explore product availability, sales performance, inventory levels, and replenishment behavior.

First I would like to thank [Ali Ahmad]([https://url.com](https://www.youtube.com/@aliahmaddata/videos)) for publishing the data and guidance on this project, click the name for channel link.



The goal is not just to report sales, but to see how demand relates to stock levels and inventory movements, and to spot potential stock risks and imbalances.

**Headline findings (2026 view):**
- Revenue is driven by **price, not volume**. Units per SKU are nearly flat, but revenue per SKU ranges widely.
- **e-commerce leads on volume** (about 35% of units and revenue). The three stores are about equal.
- **Centralized inventory** supports lean store operations. DC-001 maintains a substantial inventory buffer, with low-stock conditions occurring in only 1% of weeks, compared with 58–63% for stores
- **Frequent replenishment does not guarantee coverage.** Some of the most frequently replenished SKUs are still low in stores almost every week.

## The Business Questions

1. **Availability:** Where and when do we run low or out of stock (by SKU and location)?
2. **Sales impact:** Which SKUs and locations drive the most sales volume and revenue proxy (`quantity × unit price`)?
3. **Inventory efficiency:** Which SKUs are consistently overstocked versus fast-moving?
4. **Replenishment behavior:** How often do replenishments happen, and for which SKUs and locations?
5. **Data alignment:** Do inventory movements and snapshots broadly reconcile with sales patterns directionally?

## Tools Used

- **DuckDB and SQL:** Querying, cleaning, joining, and transforming sales, inventory snapshot, product, and inventory movement data.
- **Visual Studio Code:** Working with the SQL transformation workflow.
- **Power BI:** Modeling the prepared data, creating DAX calculations, and building interactive report pages.

## Repository Structure

- `bronze`: tables loaded.
- `silver`: cleaning and data quality checks.
- `gold`: analysis-ready fact and dimension tables used by Power BI.
- `dashboard PBI`: a pdf copy of the dashboard

## Data Preparation and Cleanup

I implemented the Medallion Architecture using DuckDB, python and SQL, organizing the data transformation process into three layers:

- **Bronze:** Raw source data, retained as the starting point for processing.
- **Silver:** Cleaned records and made data quality checks, including checks on product identifiers and date fields.
- **Gold:** Analysis-ready fact and dimension tables for the Power BI model, having weekly granularity.

The project connects several types of records:

- **Sales:** Quantity sold and unit price for analyzing volume and revenue proxy.
- **Inventory snapshots:** On-hand quantities for evaluating availability and inventory exposure.
- **Inventory movements:** Replenishments, sales movements, and adjustments for understanding changes in stock.
- **Inventory exposure:** compiling the facts from the inventory, movement and sales on weekly basis.
- **Product and location dimensions:** Attributes used to slice the results, including product category and time.


### Key definitions

- **Revenue proxy:** `Quantity × UnitPrice`, calculated per row and then summed.
- **Low Stock Flag:** when week-end on-hand quantity is under 20 units, otherwise 0.
- **Low Stock %:** flagged snapshot rows divided by total snapshot rows.
- **Replenishment count:** number of `REPLENISH` movement records, by SKU and destination location.
- **Net movement** sum of weekly moved inventory

## The Analysis

### 1. Availability: Where and when does stock run low?

**Approach:** I analyzed weekly on-hand quantities and a low-stock percentage, then compared these across months, categories, locations, and SKUs. I also grouped on-hand quantities into ranges (`0-20`, `21-50`, `51-100`, and `100+`) to see how inventory is distributed.

**Dashboard visuals:**

![Inventory_Analysis](Images_/Inventory_Analysis.png)

**Insights:**
- **When:** the overall low-stock percentage is 53% in January, then settles around 36-41% from February to November. It rises to 44% in December, alongside the late-year sales increase therefore the low stock percentage increases.
- **Where**: Physical stores show the greatest need for inventory monitoring, with low-stock rates of 58%–63%, compared with 17% for WEB and 1% for DC-001. Average inventory per SKU is also considerably lower at stores (19–21 units) than at WEB (56) and DC-001 (300).
- **By SKU:** several SKUs are low in stores almost every week, for example SKU-0034 (87-98% across the three stores), SKU-0029, SKU-0021, and SKU-0037, while the DC holds roughly 200-300 units of the same SKUs. The stock exists in the network but is not reaching the stores.
- **By category:** Electronics (47%) and Household (45%) have the highest low-stock share, Grocery (37%) and Personal Care (35%) the lowest.
- The `0-20` range contains approximately 4.4K snapshot records, more than any other range. This is due to it being a count of SKUs from location on different week records, not distinct products.
- **Important to note that:** the low-stock rule is a flat threshold of 20 units for every SKU and location. Stores hold small quantities by design, so they are flagged more often almost by definition. For example, SKU-0034 sells roughly 4 units per week in a store, so 8-10 units on hand is about two weeks of cover: thin, but less severe than a 90%+ low-stock rate sounds. Low stock is also not the same as out of stock, and the report does not separately count zero-stock weeks.

### 2. Sales impact: Which products and locations drive sales?

**Approach:** I combined sales quantities with product information and used quantity multiplied by unit price as a revenue proxy. I explored sales by month, category, SKU, and location.

**Dashboard visuals:**
![Sales_Analytics](Images_/Sales_Analytics.png)

**Insights:**
- The 2026 report totals approximately **529.08K** in sales proxy and **35K** units sold (35,076).
- **Electronics** contributes the largest category sales proxy at **226,561.93**, followed by **Personal Care (123,893.92)**, **Household (110,691.50)**, and **Grocery (67,934.91)**.
- Monthly sales are highest in **December (60,552.13)** and **November (58,263.28)**, driven mainly by Electronics.
- **Revenue is driven by price, not volume.** The top SKUs all sell about 800-970 units, but revenue ranges from 51,191 (SKU-0034, about 56 per unit) to under 14,000 (SKU-0028, about 16 per unit). Electronics leads revenue despite selling the fewest units.
- The top three SKUs (SKU-0034, SKU-0026, SKU-0033) bring in about 129K, roughly 24% of total revenue.
- **WEB** is the largest location at 185K revenue (about 35%) and 12,397 units, while each store contributes 114-116K and about 7,500 units. WEB leads on volume, not on price.

### 3. Inventory efficiency: What looks overstocked or fast-moving?

**Approach:** I compared sales against on-hand inventory and low-stock percentage across categories, locations, and SKUs.

**Dashboard visuals:**

![Executive Overview_Highlight](Images_/Executive_Overview_Highlight.png)

**Insights:**
- The clearest imbalance is by **location**: DC-001 holds roughly 300 units per SKU with almost no low-stock weeks, while stores hold under 25. Surplus sits in the distribution center, not in stores.
- Grocery has the highest unit sales and Personal Care is also lean, with the lowest low-stock shares (37% and 35%). Electronics and Household show the most low-stock exposure.
- These charts provide **screening signals**, not definitive overstock classifications. Confirming that a SKU is *consistently* overstocked or fast-moving would require a defined time window and business rule, such as weeks of supply or inventory turnover, which this project does not yet include.

### 4. Replenishment behavior: How often does replenishment happen?

**Approach:** I used inventory movement records, filtered to `REPLENISH`, and counted replenishment events by SKU and destination location (`ToLocationID`). I also looked at net movement and movement volumes by type.

**Dashboard visuals:**
![Movement_Analysis](Images_/Movement_Analysis.png)

**Insights:**
- Replenishment frequency is uneven across SKUs. SKU-0025 (83 events), SKU-0021 (82), and SKU-0019 (79) are replenished most often, around 20-26 times per store. Other SKUs receive only about 22-27 events in total.
- **Frequent replenishment does not guarantee coverage.** SKU-0021 and SKU-0025 are among the most replenished SKUs, yet they are low in stores 87-100% of weeks, so drops are too small or too slow relative to demand.
- WEB receives fewer replenishment events per SKU than the stores, yet remains the best covered location.
- Replenishment and sale movement volumes are both roughly **35K-36K units**, while adjustments are much smaller. Net movement changes direction across months, including **+1,723 in January**, **-639 in March**, and **+741 in August**.

### 5. Data alignment: Do sales, movements, and snapshots tell a consistent story?

**Approach:** Summed the net moved quantity across the year for all movement cases, represented on a graph where the negative values reflects a sale and the positive value reflects a replenishment whether the direction of stock changes makes sense in relation to sales and replenishment activity.

**Dashboard visuals:**
![Movement_Analysis_Highlight](Images_/Movement_Analysis_Highlight.png)

**Insights:**
- **Sales and movements agree.** Total quantity sold (35K) matches the quantity of `SALE` movements (35K).
- Replenishments (36K) run slightly above sales (35K), so inventory grows modestly over the year. That is a directional observation and does not by itself show healthy stock, as the Q1 results show stores still running low.

## What I Learned

### From the data

- Strong sales do not automatically mean healthy inventory: availability and replenishment patterns need to be considered alongside demand.
- Revenue differences across SKUs came from price, not volume, which a units-only view would have missed.
- Low-stock exposure varies substantially by month, category, and especially location.
- Inventory efficiency and reconciliation questions need precise definitions and matching data grains before firm conclusions can be drawn.

### From building it

- How to structure a data pipeline into Bronze, Silver, and Gold layers using SQL and DuckDB.
- Why cleaning product keys and dates matters before joining data sources.
- How to build a Power BI model with fact and dimension tables.
- How to distinguish row-level calculations, DAX measures, and aggregation behavior. For example, multiplying two separate sums is not the same as summing a row-level product, and I caught this when a total no longer matched its parts.
- Why a flat threshold can reflect location size more than a real availability problem, and why measure names such as `Low Stock %` should say exactly what they compute.
- How to use report filters, KPI cards, charts, and detailed tables to connect technical calculations to business questions.


## Conclusion

This project turns sales, inventory snapshots, and stock movements into a connected supply chain dashboard. The 2026 report view shows a sales proxy of about **529K** from approximately **35K units sold**, with revenue driven by price and WEB leading on volume. Availability is the main risk: stores run low in most weeks while the distribution center holds the surplus, and replenishment frequency does not line up with where coverage is weakest. No single dataset answers every operational question: sales show demand, snapshots show availability, and movements help explain how inventory changes. Bringing them together makes it easier to identify where deeper investigation is needed.

---
