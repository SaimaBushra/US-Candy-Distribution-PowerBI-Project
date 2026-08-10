# US Candy Distribution Network: Sales Performance & Supply Chain Optimization

## Dashboard Preview

![Project Preview](Images/Project_GIF.gif)

[View Live Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNjI4MGQ5ZGItNjBmOS00MTEwLWI3MmUtZDgxZDk0MGRhZTdjIiwidCI6IjAxMTAwNGI4LWNjYzQtNDVmZC1iYTcxLTk3MTVjOWQ4NjMzNyIsImMiOjEwfQ%3D%3D&pageName=ead28f778c2d31e30d46)



# Project Overview

Selling candy at scale is harder than it looks. With thousands of orders spread across multiple factories, product divisions, and US regions, the real challenge isn't moving product, it's knowing which products are actually making money, which factories are serving the wrong customers, and where the next dollar of growth should come from.

I analyzed the US Candy Distributor dataset from Maven Analytics and built a four-page Power BI dashboard to help business leaders make faster, smarter supply chain and portfolio decisions. By modeling factory-to-region profitability, ranking products by margin efficiency, and mapping the geographic spread of sales against factory locations, the dashboard exposes a striking reality; the highest-margin division barely registers in total sales, one factory produces an entire division at near-zero profit, and nearly all revenue flows from a single product line. Six data-backed recommendations turn those findings into a concrete action plan.


# Problem Statement
A candy distributor operating across multiple US regions faces a critical visibility gap, raw transactional data across factories, products, and customers exists, but no consolidated view to drive decisions.

## Core Challenges
*	The business lacks visibility into which product lines are genuinely driving bottom-line profitability versus those that are simply generating high sales volume.
*	Corporate revenue is dangerously consolidated within a single product division, leaving the organization exposed to market volatility without any early-warning mechanism.
*	Factory-to-region assignments are fundamentally unoptimized, causing distant facilities to fulfill regional demand at deeply degraded profit margins.
*	A lack of strict routing discipline leads to erratic, costly utilization of premium shipping tiers (Same Day/First Class) on low-margin products.
*	The lack of reliable delivery timeframes and explicit freight cost metrics forces management into a purely reactive operational stance.

## Objectives
*	Build a clean, reliable data model connecting sales, product, factory, and geographic data
*	Develop a metric framework covering sales, profitability, and target attainment
*	Identify the highest-margin growth opportunities hiding within the existing portfolio
*	Surface factory-region inefficiencies and recommend concrete reassignments
*	Deliver an interactive dashboard that translates findings into executive-ready decisions
The motivation is straightforward; businesses that only track total sales miss the margin story entirely. This project exists to find that story and make it actionable.

# Power BI Skills Demonstrated

## Advanced
*	Snowflake schema data modeling with inactive relationships and USERELATIONSHIP()
*	TREATAS() for virtual relationships across mismatched grain tables
*	Time intelligence DAX; SAMEPERIODLASTYEAR(), CALCULATE() with date context
*	What-If parameter with dynamic DAX measures for scenario simulation
*	Bookmark-based toggle navigation and reset buttons
*	Conditional formatting via rules across matrix and bar visuals
*	Route map integration with aggregated state-centroid coordinates

## Intermediate
*	Power Query data profiling, column quality checks, and anomaly detection
*	M code transformations: padding, locale-based date parsing, grouping for centroid calculation
*	DIVIDE(), MAXX(), TOPN(), CONCATENATEX() for analytical measures
*	ALL(), ALLEXCEPT(), VALUES() for filter context manipulation

## Foundational
*	Star/snowflake schema design principles
*	Fact vs dimension table identification
*	Calculated columns vs measures distinction
*	Report page design: canvas sizing, sidebar navigation, slicer syncing
*	Dual-axis clustered bar charts, scatter plot quadrant analysis
*	KPI cards with reference values, trend axis, and delta indicators

# The Dataset

The dataset is sourced from Maven Analytics and represents a synthetic US candy distribution business. It spans 2021-2024 across 5 tables covering sales transactions, product details, factory locations, geographic data, and sales targets.

[Maven Analytics US Candy Distributor Dataset](https://mavenanalytics.io/data-playground/us-candy-distributor)

## Data Dictionary
### Sales (Fact Table)
Core transactional table. 10,194 line items across 8,549 distinct orders (1,373 multi-product). Captures order and ship dates, customer location, product, units, sales revenue, cost, and gross profit. Divisions: Chocolate, Sugar, Others. Regions: Atlantic, Pacific, Interior, Gulf. Ship modes: Standard, First, Second Class, Same Day.
Note: Ship Dates appear in 2026–2030 due to a consistent synthetic offset, documented in data quality notes.

### Products (Dimension Table)
Product catalogue mapping each product to its division and source factory. Contains unit price and unit cost as reference values. 5 factories: Lot's O' Nuts, Wicked Choccy's, Sugar Shack, Secret Factory, The Other Factory.

### Factories (Dimension Table)
Factory names with latitude and longitude coordinates. Used for geospatial mapping of manufacturing origins.

### US Zips (Dimension Table)
US postal code reference table providing city, state, latitude/longitude, population, density, county, and timezone per zip code. Used to enrich customer locations and generate state-level geographic aggregations.

### Targets (Fact Table)
Division-level sales targets for 2024 only. Intentionally disconnected from the data model, virtual relationship handled via TREATAS() in DAX to manage the granularity mismatch between annual targets and transactional sales data.


# Business Intelligence Implementation

## Data Preparation & Modeling

### ETL & Data Cleaning
All data was loaded and transformed in Power Query before modeling. Key steps:
*	ZIP codes cast to text and padded to 5 digits to prevent leading zero truncation
*	Order Date and Ship Date parsed to correct date format using locale settings
*	parent_zcta column dropped, was entirely empty with no usable data
*	A custom Date table created spanning MIN(Order Date) to MAX(Order Date)
*	A custom state coordinates table was created to implement the route map visual 
*	All remaining columns validated for correct data types and formatting

### Exploratory Analysis
Formal EDA was not performed as a separate step, in Power BI, data understanding emerges naturally through ETL, modeling, and visual building rather than a dedicated notebook phase. Key discoveries such as the date offset and ZIP formatting issues were identified during transformation and treated as the exploratory layer.


### Data Quality & Anomalies
1.	**Ship Date offset:** All Ship Dates are consistently offset from Order Date by ~5 years and 179 days across every record, extending Ship Dates into 2026-2030. This is an intentional characteristic of the synthetic dataset, not a data error. No correction applied.

2.	**Days to Ship unusable:** A 'Days to Ship' calculated column was created but yields values in the 2,000-2,011 day range, a direct consequence of the date offset. Absolute delivery time analysis is therefore meaningless. Ship Mode is used as the shipping efficiency proxy instead.
3.	**Ship Mode context:** In a real dataset, Same Day would show ~0-1 days, First Class ~2-3 days, Standard Class ~5-7 days. Here all modes show ~2,000 days uniformly, the offset applies regardless of ship mode, making inter-mode delivery time comparison invalid.
4.	**ZIP code formatting:** ZIP codes were stored as numeric, causing leading zeros to be dropped. Resolved by casting to text and applying 5-digit padding in Power Query.
5.	**'parent_zcta' column empty:** Dropped during cleaning, contained no data across any record.


### Data Modeling
**Snowflake Schema**; fact_sales connects to most dimensions directly, with one snowflake arm where dim_factories hangs off dim_products rather than the fact table.

![Data Model Screenshot](Images/Data_Model.png)

#### Relationships
*	dim_factories → dim_products  (Factory · 1:M)
*	dim_products → fact_sales (Product ID · 1:M)
*	dim_USzips → fact_sales (zip → Postal Code · 1:M)
*	dim_date → fact_sales (Date → Order Date · 1:M) 
*	dim_state_centroids → fact_sales (State · 1:M)
*	fact_targets: disconnected (virtual relationship via TREATAS())


#### Design Decisions
*	**Targets table disconnected:** fact_targets exists at Division grain, not transaction grain. Connecting it physically would produce incorrect aggregations. A virtual relationship is handled via TREATAS() in DAX instead.
*	**State centroids as a separate dimension:** average latitude/longitude per state was derived from dim_USzips in Power Query and loaded as dim_state_centroids to enable clean one-line-per-state route mapping on the geospatial page.

### DAX Measures
All measures are stored in a dedicated '_Measures' table to keep the model clean. Built in four layers:

#### Base measures
Core aggregations forming the foundation for all derived calculations: Total Sales, Total Cost, Total Gross Profit, Total Units Sold, Total Orders (distinct count).

#### Derived measures
Efficiency and unit economics metrics built on top of base measures: Gross Profit Margin %, Sales per Unit, Sales per Order, Profit per Unit, Profit per Order, Avg Days to Ship.

#### Target & performance
2024-scoped measures handling the granularity mismatch between transactional sales and division-level targets. Total Target 2024 uses TREATAS() for a virtual relationship. Sales vs Target % compares 2024 actuals only against the annual target to prevent multi-year inflation.

#### Time intelligence
Period-over-period comparisons using SAMEPERIODLASTYEAR(), DATEADD(), and TOTALYTD(): previous month (Sales PM), last year (Sales LY, Sales LY YTD), MoM % change, and YoY % change. ISINSCOPE() is used to suppress blank or misleading values when month-level context is absent.

## Dashboard & Insights



### 1.	Executive Summary
The executive summary page provides a single-view health check of the entire business across 2021-2024, enabling senior stakeholders to capture the organization's performance at a glance.

![Executive Summary Page](Images/1Executive_Summary.png)

#### KPIs 
Surface total sales, total orders, total cost, gross profit, profit margin %, and orders growth, sales trend and gross profit trend at a glance, with previous month deltas on trend cards.
#### Sales & Profit trend (2021-2024) 
Reveals a highly consistent annual seasonality; Q1 demand resets each year followed by a continuous upward trajectory peaking in Q4, reflecting holiday distribution cycles. The parallel alignment of Sales and Gross Profit lines confirms stable margin preservation across all periods, indicating effective COGS management even during peak quarters.
#### Sales by Division
Exposes a severe revenue concentration. Chocolate dominates at ~$131K, Others contributes ~$9K, and Sugar registers just $349. The business is dangerously dependent on a single division; any demand softening in Chocolate directly threatens total revenue.
#### Gross Profit Margin % by Division
Completely reframes the division story. Sugar, despite $349 in sales, delivers the highest margin at 68.1%, marginally above Chocolate's 67.45%. Others trail at 44.97%. Sugar is not a failing division; it is the most margin-efficient division in the portfolio with near-zero commercial reach; a distribution and visibility problem, not a product problem.
#### Sales vs Target % (2024)
Shows overall 104.37% attainment; the business exceeded its 2024 target. However, the divisional breakdown tells a more complex story: Chocolate overperformed at 160.6%, Others at 115.6%, while Sugar collapsed at just 0.78% of its $15K target. Chocolate and Others carried the entire business against Sugar's near-total commercial failure.
#### Orders by Ship Mode 
Shows Standard Class dominating at ~5,100 orders (~60% of volume), confirming a price-sensitive customer base comfortable with longer fulfillment windows. Premium tiers drop sharply; Second Class (1.7K), First Class (1.3K), Same Day (0.4K), indicating fast shipping is an exception-handling channel rather than a standard expectation. This concentration in Standard Class enables efficient, low-cost warehouse batch processing.


### 2.	Product Insights
The product insights page drills below division-level summaries to individual product performance, enabling portfolio-level decisions on what to scale, reprice, or cut.

![Product Insights Page](Images/2Product_Insights.png)

#### Top 5 / Bottom 5 Products by Total Sales
Uses a bookmark toggle to switch between rankings within the same canvas space. Top 5 identifies revenue-generating priorities deserving shelf space and supply chain reliability. Bottom 5 flags discontinuation or repricing candidates; cross-referenced against margin % to distinguish genuinely weak products from high-volume low-margin ones.
#### Gross Profit Margin % by Product
Reveals products that appear healthy at division level but are margin-draining at the SKU level. Conditional color formatting (green ≥65%, yellow 50-65%, orange ≤50%) makes underperformers immediately visible. A high gross profit product with low margin % signals a repricing or cost-reduction opportunity.
#### Gross Profit vs Gross Profit PM by Quarter
Confirms the same seasonality pattern observed on Page 1 but at profit granularity. Total Gross Profit grew steadily from $18.9K in 2021 to $30.9K in 2024. A sharp, recurring Q1 contraction appears every year; actual profit drops significantly against the previous month baseline, signaling post-holiday demand collapse or unabsorbed overhead at year-start. Q3 consistently breaks above its PM baseline, building momentum into Q4 which delivers peak profit volume annually. The line traces a repeating upward staircase: Q1 drop, Q2 recovery, Q3 surge, Q4 peak.
#### Profit per Unit by Division and Product
Strips out volume entirely to ask a pure efficiency question, which division keeps the most profit per unit sold? Two products from Others and Sugar division emerges as top 2 tallest bars despite having least units sold, making the anomaly visually undeniable: the problem is commercial reach, not product quality or cost structure. 
#### Products by Units Sold vs Profit per Unit
Is the most strategically powerful visual in the dashboard. Products are plotted across four quadrants by division:
*	**Stars** (high units, high profit): none identified; a gap worth noting
*	**Hidden Gems** (low units, high profit): 1 Sugar and 1 Others product; undermarketed, high-return opportunities
*	**Reprice** (high units, low profit): all Chocolate products; high volume but profit under pressure
*	**Review** (low units, low profit): majority of Sugar and Others products; weak on both dimensions


### 3.	Geospatial & Supply Chain

The geospatial page maps the physical distribution network; factory origins, customer states, and supply chain efficiency, translating geographic data into operational decisions.

![Geospatial_and_Supply_Chain Page](Images/3Geospatial_and_Supply_Chain.png)

#### Route Map 
Visualizes factory-to-state supply corridors using the Route Map visual, with origin coordinates from dim_factories and state-centroid destinations derived from dim_USzips. Encodes division via legend; revealing which factories have the longest route to carry any division supply and which corridors are potentially misaligned geographically. Filtering by Division slicer isolates each product line's routing pattern, directly answering which divisions are being served from geographically inefficient factories.
#### Factory Performance Matrix
Presents a Factory × Region grid with Total Sales and Profit Margin % as the values. These values can be sorted to obtain the most and least selling regions / states. The matrix is cross-filterable with the route map, so selecting a region / state highlights the origin-to-destination routes under it simultaneously.
#### Total Sales & Gross Profit by Region 
Quantifies regional revenue and profitability side by side. Pacific leads total sales at $46K, establishing it as the priority region for inventory and sales allocation. The visual identifies whether high-revenue regions are also margin-efficient or simply high-volume; the gap between a tall sales bar and a short margin bar signals a distribution cost or pricing problem in that region.
#### Ship Mode Usage by Region 
Reveals whether premium shipping tiers are being deployed strategically or wastefully. Two patterns emerge as key reads:
*	**Optimized utilization:** a region dominated by Standard Class with selective First Class usage on profitable lines signals cost-effective logistics management
*	**Inefficient utilization:** a region showing disproportionate Same Day or First Class usage on low-margin sales signals shipping discipline failure, leaking profit to emergency freight costs
Together these four visuals form a connected supply chain narrative, from physical route mapping to factory margin performance to regional revenue and logistics efficiency.


### 4.	Insights & Recommendations

The final page consolidates all analytical findings into a single decision-support view, moving from observation to action. It is designed for executives and strategic stakeholders who need conclusions, not charts.

![Insights_and_Recommendations Page](Images/4Insights_and_Recommendations.png)

#### KPI Insight Cards
These lead the page with three headline findings requiring immediate attention:
1.	**Division Opportunity:** Sugar delivers 68.1% gross profit margin while contributing less than 1% of total sales; the highest-return growth opportunity in the portfolio requiring no operational change

2.	**Revenue Dependency:** 92.9% of total sales flow from Chocolate alone; a single-division concentration that exposes the entire business to demand-side risk
3.	**Margin Laggards:** 5 products identified as bottom-margin performers; candidates for repricing, cost renegotiation, or discontinuation to improve portfolio efficiency

#### Factory-to-Division Profit Margin Matrix
Maps every Factory-Division combination against its Profit Margin %, with conditional formatting applied; green (highest) to red (lowest). Any red cell represents a misaligned pairing, where a factory is producing a division at unsustainable margin.
#### What-If Sales Growth Simulator 
Is an interactive scenario tool built on a Power BI What-If parameter (0-200% range, 5% increments). The slider drives live outputs; Projected Profit in absolute dollars, Profit Uplift over the current baseline, all updating in real time. Stakeholders can identify the minimum growth rate required to hit a profit threshold, quantifying the financial case for any strategic initiative.


# Strategic Recommendations

**1. Expand Sugar division distribution commercially**

Sugar delivers the highest gross profit margin in the portfolio at 68.1%, marginally above Chocolate's 67.45%, yet contributes less than 1% of total sales ($349 against $131K). This is not a product failure; it is a commercial invisibility problem. Prioritizing sales outreach, shelf placement, and distribution agreements for Sugar requires zero factory or logistics changes and represents the highest margin-per-dollar growth opportunity available to the business today.

**2. Reduce revenue dependency on Chocolate**

Chocolate drives 92.9% of total revenue, a concentration level that creates existential exposure. Any supply disruption, demand softening, or competitor entry in the Chocolate segment directly threatens the entire business. Actively investing in Others and Sugar division growth to bring Chocolate's share below 70% over the medium term would meaningfully reduce this structural risk without cannibalizing existing revenue.

**3. Reassign Others division production away from The Other Factory**

The Other Factory produces the 'Others' division at just 7.7% gross profit margin, compared to 60% at Sugar Shack and 50% at Secret Factory for the identical division. This 52+ percentage point gap confirms a severe manufacturing cost inefficiency at The Other Factory for this product line. Reassigning Others production to Sugar Shack or Secret Factory would recover margin immediately with no product, pricing, or customer-facing changes required.

**4. Audit lowest-margin factory-to-region corridors**

Five factory-region pairings deliver the lowest profit margins in the network: Gulf ← Lot's O' Nuts, Secret Factory, Wicked Choccy's; Pacific ← Sugar Shack; Interior ← The Other Factory. Each corridor is a candidate for production cost renegotiation, route consolidation, or reassignment to a geographically closer factory already serving that region, with the goal of improving margin without reducing supply coverage.

**5. Consolidate longest shipping routes**

The network's longest distance routes: Atlantic ← Lot's O' Nuts; Pacific ← Secret Factory, The Other Factory, Wicked Choccy's; Gulf ← Sugar Shack, carry the longest shipping routes and delivery risk exposure. For each, the primary question is whether a factory already operating in or near the destination region could absorb the volume at equal or better margin, eliminating the long-haul cost burden entirely.

**6. Prioritize Pacific region for sales and inventory allocation**

Pacific leads all regions in total sales at $46K. Concentrating inventory buffer, promotional spend, and sales effort here delivers the highest return on commercial investment, doubling down on the market already demonstrating the strongest demand signal. 


# Conclusion

This project demonstrates a full business intelligence workflow, from raw transactional data to executive-ready, decision-driven insights. Through data modeling, DAX metric development, and four-page interactive dashboard design, the analysis surfaces findings that raw numbers alone would never reveal: the highest-margin division is commercially invisible, one factory produces an entire division at lower profit, and a single product line carries 92.9% of total revenue risk. The six strategic recommendations are fully data-backed and actionable without additional data collection. The result is a dashboard that doesn't just display what happened, it tells decision-makers exactly what to do next and why. And through this project, I've demonstrated not just technical proficiency in Power BI, but the ability to think analytically, ask the right questions of the data, and translate complex findings into decisions a business can act on.







