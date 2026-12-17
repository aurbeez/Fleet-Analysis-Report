# Fleet Analysis Dashboard
An interactive Power BI dashboard analyzing print fleet health, multi-year print volume trends (2017–2022), colour vs. monochrome cost drivers, and duplex (double-sided) sustainability adoption across ministries and geographic locations.
![Dashboard Overview Preview](images/Dashboard_Overview.gif)
<p><i>(If the gif doesn't play automatically, press the play button)</i></p>

## Key Insights & Executive Summary
| Metric | Value | Business Context |
| :--- | :--- | :--- |
| **Total Fleet Size** | **505 devices** | Distributed across Urban (88.12%), Rural (7.72%), Remote, and Unknown sites |
| **Operational Fleet** | **490 (97.03%)** | High overall availability |
| **Average Device Age** | **5.98 years** | Metric for forecasting upcoming device refresh cycles |
| **Total Print Volume** | **216M pages** | Peaked in 2019 (~60M) before declining significantly in 2020–2021 |
| **Colour Print Share** | **38.04%** | Primary cost-reduction lever due to higher per-page colour printing costs |
| **Simplex vs. Duplex** | **56.70% / 43.30%** | Major sustainability opportunity; shifting defaults to duplex cuts paper waste |

* **Urban vs. Rural Duplex Gap:** Duplex printing is heavily concentrated in Urban locations (55M pages) compared to Rural (4M) and Remote sites. Standardizing printer driver defaults and policies in non-urban offices represents a high-impact sustainability win.
* **Fleet Composition:** Colour MFD LaserJets (346) and Small Mono MFDs (118) account for the majority of the fleet.

---

## Dashboard Pages & Features

### 1. Overview
Provides a high-level snapshot of fleet capacity, operational status, multi-year print volume trends, and breakdowns by Ministry and Device Category.
* **Interactive Filters:** Location Type and Ministry slicers.
* **Drill-Through:** Select any bar in **Fleet Size by Device Category** and use the drill-through button (`Ctrl+Click` in Desktop) to inspect individual devices on the Device Details page.

![Overview Page Preview](images/Overview_Page.png)

### 2. Device Details
Delivers granular, serial-number-level device reporting alongside yearly Colour vs. Mono proportions and Simplex vs. Duplex splits.
* **Standalone & Drill-Through Ready:** Includes a bookmark-powered **Reset Filters** button so users can clear drill-through context and explore the entire fleet directly.
* **Interactive Filters:** Device Category and Ministry slicers.

![Device Details Page Preview](images/Device_Page.png)

### 3. Location Details
Maps device distribution geographically using latitude and longitude, sizing bubbles by fleet count and colour-coding by operational status.
* **Location Type Analysis:** Compares fleet share and duplex volume across Urban, Rural, Remote, and Unknown sites, paired with actionable policy callouts.
* **Interactive Filters:** City and Ministry slicers.

![Location Details Page Preview](images/Location_Page.png)

---

## Data Cleaning & Transformation (Power Query)

* **Resolving Orphan Records:** Executed a **Left Anti Join** between `Usage Data` and `Fleet` to isolate serial numbers present in usage logs but missing from the master fleet table, then appended them to `Fleet` so no print volume was dropped.
* **Protecting Aggregations:** Left missing `Age` values as `null` rather than `0` for newly appended records to prevent artificially lowering the Average Device Age calculation.
* **Schema Disambiguation:** Renamed overlapping `Area` columns to `Ministry Code` (in `Ministry Key` and `Fleet`) and `Location Type` (in `Geo Location`) for clarity across joins and visuals.
* **Data Quality & Standardization:** Audited Column Distribution, Quality, and Profile; standardized text casing and trimming; corrected `"Port Mcneil"` to `"Port McNeill"` to match `Geo Location`; cast usage counts (`Mono`, `Color`, `Copy`, `Scan`, `Simplex`, `Duplex`) to Whole Numbers; and set `Year` to *Don't Summarize*.

---

## Data Modeling & DAX Highlights

![Data Model View](images/Data_Model.png)

* **Star/Snowflake Architecture:** `Usage Data` serves as the central fact table connected via a **one-to-many** relationship on `Serial Number` to `Fleet`. Supporting dimension tables (`Ministry Key`, `Geo Location`, `Model Category Key`) connect one-to-many to `Fleet`.
* **Dedicated Measures Table:** All DAX calculations are organized in a centralized `Key Measures` table, including:
* **Graceful Null Handling:** Calculated columns (`Display Ministry`, `Display Location Type`, `Display City`) using `COALESCE` and `RELATED` so unmatched records surface cleanly as `"Unknown"` in charts and slicers.
* **Core KPIs:** `Total Fleet Size` (`DISTINCTCOUNT`), `Operational Fleet Size`, `Percent Operational`, `Total Print Volume`, `Percent of Total Volume Printed in Colour`, `Average Device Age`, and `Simplex` / `Duplex` totals.

---

## UI/UX Design Choices

* **Intentional Colour Palette:** Built around muted, desaturated reds rather than pure red to maintain a cohesive brand identity without inadvertently signaling errors or missed targets.
* **Custom Navigation & Branding:** Designed the left-hand navigation panel and **R** logo placeholder in **Adobe Photoshop**, wired with page navigation buttons (`Overview`, `Device`, `Location`)[Navigate using them using `Ctrl+Click` in Desktop].
* **Visual Hierarchy:** Used rounded rectangle shape containers as card backgrounds to establish consistent spacing and clean visual grouping across all three pages.