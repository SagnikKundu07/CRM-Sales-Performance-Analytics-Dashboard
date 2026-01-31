<img width="1308" height="731" alt="image" src="https://github.com/user-attachments/assets/3a2de0e0-a704-4192-b379-b134c1cc249d" /># CRM Sales Performance Analytics - Project Documentation

## 1. Project Overview
The CRM Sales Performance Analytics project is a comprehensive Power BI solution designed to provide sales leadership with a structured, data-driven approach to evaluating team efficiency, manager performance, and product profitability. By transforming raw CRM data into actionable insights, the suite enables real-time monitoring of sales health, identifies performance bottlenecks, and provides granular visibility into the deal pipeline.

### Technical Stack
* **BI Tool:** Power BI Desktop
* **Data Modeling:** Star Schema architecture
* **Logic Framework:** Advanced DAX (Time Intelligence, Disconnected Tables, Context-aware Dynamic Subtitles)
* **Standardization:** Consistent branding using Teal (#499195) for primary highlights and Grey (#B3B3B3) for benchmarks.

---

## 2. Data Architecture

### Data Model Structure
The report is built on a Star Schema to ensure high performance and accurate filtering:
* **Fact Table:** `sales_pipeline` – Contains all transaction records, deal stages, engagement dates, and revenue data.
* **Dimension Tables:**
    * `accounts`: Firmographic data including industry sector, parent company, and headquarters.
    * `products`: Product catalog details including series categorization and suggested retail prices.
    * `sales_teams`: Organizational mapping of sales agents to their respective managers and regional offices.
    * `date_table`: A continuous calendar table supporting all time-intelligence calculations.
* **Supporting Table:** `Manager Filter Tbl` – A disconnected table used specifically for the Manager Performance Summary to enable dynamic highlighting without cross-filtering visual axes.

<img width="1098" height="722" alt="image" src="https://github.com/user-attachments/assets/5247df5f-40fc-4a72-8f3e-4eb2193fec67" />


---

## 3. Page 1: Home (Sales Summary Dashboard)

### Objective
The Home Dashboard serves as the executive nerve center, providing an immediate snapshot of organizational performance and identifying high-level trends through period-over-period comparisons.

<img width="1306" height="729" alt="image" src="https://github.com/user-attachments/assets/95c3a9c2-5488-422e-befc-409757e41523" />

### Visual Components
1. **Multi-Card Visual (Core KPIs):** Displays five primary metrics: Total Sales, Average Sales, Avg. Lead Time (Wk), New Opportunities, and Conversion Rate. Each metric includes LQ comparison and QoQ percentage variance.
2. **Agent Summary (Table):** A comprehensive ranking of sales agents across the sales lifecycle. Includes Agent Name, Total Sales, Avg. Sales, Avg. Lead Time (Wk), Conversion Rate(%), Open Deals, and Open Value.
3. **Product Summary (Table):** A snapshot of product effectiveness. Includes Product Name, Conversion Rate(%), Sales No. (#), and Total Sales.

### Page Measures
#### Core KPI Measures
* **Total Sales:** `SUM(sales_pipeline[close_value])`
* **Average Sales:** `AVERAGE(sales_pipeline[close_value])`
* **Avg Weeks to Close:**
  ```dax
  CALCULATE(
      AVERAGEX(sales_pipeline, DATEDIFF(sales_pipeline[engage_date], sales_pipeline[close_date], WEEK)),
      NOT ISBLANK(sales_pipeline[close_date]) && NOT ISBLANK(sales_pipeline[engage_date])
  ) + 0
  ```
* **New Opportunities:**
  ```dax
  COALESCE(
      CALCULATE(
          DISTINCTCOUNT(sales_pipeline[opportunity_id]),
          sales_pipeline[close_date]
      ) , 0
  )
  ```
* **Conversion Rate:** `DIVIDE(CALCULATE(COUNT(sales_pipeline[opportunity_id]), sales_pipeline[deal_stage] = "Won"), COUNT(sales_pipeline[opportunity_id]))`

#### Time Intelligence & Variance
* **LQ Measure (Generic Pattern):** `CALCULATE([Measure], PREVIOUSQUARTER(date_table[Date]))`
* **QoQ Measure %:**
  ```dax
  VAR _Current = [Measure]
  VAR _Previous = [LQ Measure]
  RETURN DIVIDE(_Current - _Previous, _Previous)
  ```

---

## 4. Page 2: Teams (Teams Summary Dashboard)

### Objective
Focused on operational efficiency, this dashboard identifies bottlenecks in the active pipeline and analyzes sales concentration across sectors and industries.

<img width="1303" height="734" alt="image" src="https://github.com/user-attachments/assets/0b3e0402-2529-4f90-8dd6-9c1f9c0cad59" />

### Visual Components
1. **Sales Area (Bar Chart):** Displays revenue concentration by Sector with drill-down capabilities to Product and Account.
2. **Sales Detail (Table):** A granular list of accounts and specific opportunities, used primarily for identifying "Stale Deals."

### Page Measures
* **Deal Age (Wk):**
  ```dax
  VAR _StartDate = SELECTEDVALUE(sales_pipeline[engage_date])
  VAR _CloseDate = SELECTEDVALUE(sales_pipeline[close_date])
  VAR _EndDate = IF(ISBLANK(_CloseDate), [Maximum Date], _CloseDate)
  RETURN DATEDIFF(_StartDate, _EndDate, WEEK)
  ```
* **CF Stale Deal:**
  ```dax
  VAR _currentDealAge = [Deal Age (Wk)]
  VAR _avgLeadTimeDays = [Avg Weeks to Close]
  RETURN IF(_currentDealAge > (_avgLeadTimeDays * 2), "#B3B3B3", "#499195")
  ```

---

## 5. Page 3: Managers (Managers Summary Dashboard)

### Objective
Provides competitive benchmarking by comparing a selected manager's performance against the rest of the management team.

<img width="1308" height="731" alt="image" src="https://github.com/user-attachments/assets/e43f3391-5a0a-4915-8844-7978d1e99dd7" />

### Visual Components
1. **6 Bar Charts:** Displays Total Sales, Deals Won, Conversion Rate, Avg. Lead Time (Wk), Open Deals, and Avg. Sales by Manager.
2. **Dynamic Highlighting:** Uses a disconnected table slicer to highlight the selected manager in Teal while others remain Grey.

### Page Measures
* **CF Manager Highlight:**
  ```dax
  VAR _filterTblManager = VALUES('Manager Filter Tbl'[manager])
  VAR _visualManager = SELECTEDVALUE(sales_teams[manager])
  VAR _isFiltered = ISFILTERED('Manager Filter Tbl'[manager])
  RETURN SWITCH( TRUE(),
      NOT(_isFiltered), "#499195",
      _visualManager IN _filterTblManager && _isFiltered, "#499195",
      "#B3B3B3"
  )
  ```
* **TF Manager Subtitle (Standardized Template):**
  ```dax
  VAR _managerName = SELECTEDVALUE('Manager Filter Tbl'[manager])
  VAR _lqVal = CALCULATE([Selected Measure], PREVIOUSQUARTER(date_table[Date]), REMOVEFILTERS(sales_teams), sales_teams[manager] = _managerName)
  RETURN "Last Quarter for " & _managerName & " was " & FORMAT(_lqVal, "$#,0.00K")
  ```

---

## 6. Page 4: Products (Product Summary Dashboard)

<img width="1303" height="733" alt="image" src="https://github.com/user-attachments/assets/835e3094-798b-4a47-a96e-0eb4ffbef076" />

### Objective
Evaluates product-level demand and inventory risk by comparing costs against sales velocity.

### Visual Components
1. **Product Performance Matrix (Table):** Lists Product, Series, Sales Price, Sales Number, Total Sales, and Sales Profit.
2. **Monthly Sales Trend (Stacked Bar Chart):** Breaks down revenue by Month and Product Series.

### Page Measures
* **Expected Sales Value:** `SUMX(sales_pipeline, RELATED(products[sales_price]))`
* **Sales Profit:** `[Total Sales] - [Expected Sales Value]`
* **YTD Total Profit:** `TOTALYTD([Sales Profit], date_table[Date])`

---

## 7. Page 5: Opportunities (Opportunities Summary Dashboard)

<img width="1306" height="730" alt="image" src="https://github.com/user-attachments/assets/6c7f12c4-ff0b-43c6-be1e-4f52b77706c5" />

### Objective
The "Ground Truth" view, providing a complete audit trail of the currently open pipeline.

### Visual Components
1. **Opportunity Detail (Table):** Lists Opportunity ID, Account Name, Deal Stage, Engage Date, Sales Agent, and Product Value.

---

## 8. Visual Design and UX Patterns

### Interaction Logic
* **Sync Slicers:** The **Year**, **Quarter**, and **Regional Office** slicers are synchronized across all five pages to maintain a consistent analytical context and ensure a seamless user experience during navigation.
* **Edit Interactions (Manager Performance):** On the Managers page, the Manager slicer has interactions **disabled** for the visual axes of the bar charts. This specific configuration allows the charts to display the full team for benchmarking while the **CF Manager Highlight** DAX measure (which remains reactive to the slicer) identifies and highlights only the selected manager.

### Formatting Standards
* **Currency & Numerical Formatting:** To ensure maximum readability in high-level summaries, all financial values are formatted to two decimal places. Large values are dynamically scaled using "K" (Thousands) or "M" (Millions) suffixes within the DAX `FORMAT` strings.
* **Conditional Formatting:** All charts and tables utilize **Field-Value based formatting** rather than static rules. This ensures that the Teal/Grey brand standard is applied dynamically across all visuals, maintaining a unified visual language for "Highlights" vs. "Benchmarks."

---
