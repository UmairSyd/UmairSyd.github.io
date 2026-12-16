# FDIC Failed Banks Analysis – Power BI Report

## Overview

This Power BI report explores failed-bank records and presents trends and geographic breakdowns to help users understand how bank failures are distributed over time and across U.S. states and cities. It also exposes record-level details such as the acquiring institution and closing date.

The report is built around two model tables:

- **Failed Banks** – the primary table containing bank and location-related attributes.
- **Calendar** – a calendar dimension used for year- and month-based analysis.

The report uses the bank-name field as the basis for the failed-bank count shown in its charts and tables.

> **Data-source note:** The PBIX report definition identifies the model tables and fields used in the visuals, but the source connection and Power Query retrieval steps are not exposed in the report definition inspected for this README. Confirm the configured source in Power BI Desktop before publishing or documenting a source URL.

---

## Report Objectives

- Examine failed-bank counts across different years and months.
- Compare the number of failed banks across states.
- Explore the state and city distribution of failed-bank records.
- Review acquiring-institution and closing-date details.
- Allow users to explore trends and details through Power BI visual interactions and filters.

## Report Structure

The PBIX contains two report pages.

### Page 1 – Main Analysis

This page combines time-series, geographic, and record-detail visuals.

| Visual | Fields used | Purpose |
|---|---|---|
| Column chart – failed banks by month | `Calendar[Month]`; count of `Failed Banks[Bank Name]` | Compares failed-bank counts across months. |
| Line chart – failed banks by year | `Calendar[Year]`; count of `Failed Banks[Bank Name]` | Shows the yearly trend in failed-bank records. |
| Bar chart – count by state | `Failed Banks[State]`; count of `Failed Banks[Bank Name]` | Compares failed-bank counts across states. |
| Matrix/table – state and city breakdown | `Failed Banks[State]`, `Failed Banks[City]`, and bank-name count | Provides a geographic breakdown from state to city. |
| Detail table | `Failed Banks[Acquiring Institution]`, `Failed Banks[Closing Date]` | Displays acquiring-institution and closing-date information. |

### Page 2 – Report Page View

This page contains two additional visuals:

| Visual | Fields used | Purpose |
|---|---|---|
| Line chart – failed banks by year | `Calendar[Year]`; count of `Failed Banks[Bank Name]` | Provides a separate view of the year-wise trend. |
| Column chart – acquiring institution | `Failed Banks[Acquiring Institution]`; count of `Failed Banks[Bank Name]` | Compares failed-bank counts by acquiring institution. |

The second page is named **Report Page View** in the PBIX definition.

---

## Data Model

### 1. Failed Banks

The report visuals reference the following columns from the `Failed Banks` table:

| Column | Use in the report |
|---|---|
| `Bank Name` | Basis for counting failed-bank records. |
| `State` | State-level comparison and geographic grouping. |
| `City` | City-level detail within each state. |
| `Acquiring Institution` | Acquiring-institution analysis and detail table. |
| `Closing Date` | Closing-date detail and filtering. |

### 2. Calendar

| Column | Use in the report |
|---|---|
| `Year` | Annual trend analysis. |
| `Month` | Monthly comparison. |

The report definition confirms that both tables are used by the report visuals. The exact relationship configuration and full list of model columns should be checked in **Model view** in Power BI Desktop before making changes to the data model.

---

## Report Interactivity

The report is configured to support interactions between visuals. Selecting a data point in one visual can be used to filter or cross-highlight related information in other visuals, subject to the interaction settings in Power BI.

The visual definitions include filtering on fields such as:

- Calendar year and month
- State and city
- Acquiring institution
- Closing date
- Failed-bank name count

Users can use these dimensions to narrow the analysis and inspect the related records. The exact filter experience can vary depending on whether the report is opened in Power BI Desktop or the Power BI service and on the visual interaction settings.

---

## Key Analytical Questions

This report can help users investigate questions such as:

1. How does the number of failed-bank records change from year to year?
2. How are failed-bank records distributed across months?
3. Which states have higher numbers of failed-bank records?
4. Which cities are represented within each state?
5. Which acquiring institutions appear in the failed-bank records?
6. What closing dates are associated with the listed records?

The report provides descriptive analysis of the fields included in the model. It does not, by itself, establish the causes of bank failures or explain why a particular institution failed.

---

## Technology

- **Microsoft Power BI Desktop** – report development, data modeling, and visualization.
- **Power Query** – data preparation and transformation layer, where configured in the PBIX.
- **Power BI data model** – `Failed Banks` and `Calendar` tables.
- **Power BI visuals** – column chart, line chart, bar chart, matrix/table, and detail table.

> The PBIX definition inspected for this README confirms the report visuals and referenced fields. It does not expose enough information to document specific Power Query transformations, DAX measures, refresh schedules, or gateway configuration. Add those details only after verifying them in the PBIX or the Power BI service.

---

## How to Open the Report

1. Download or clone this repository.
2. Open `FDIC Data LWTN.pbix` using Microsoft Power BI Desktop.
3. If Power BI prompts for data-source credentials or a source path, configure the source used by the report.
4. Select **Refresh** to load the latest available data from the configured source.
5. Navigate between **Page 1** and **Report Page View** to explore the report.

### Before Publishing

- Verify the data source and confirm that credentials are configured securely.
- Refresh the model and check for refresh errors.
- Validate the `Calendar` table and its relationship to the failed-bank date field used for time analysis.
- Confirm that the bank-name aggregation represents the intended record count.
- Check visual interactions, filters, and display behavior.
- Publish to the appropriate Power BI workspace and configure permissions and refresh settings as required.

---

## Potential Future Enhancements

The following are possible extensions and are **not represented as existing features** in the inspected report:

- Add KPI cards for total failed-bank records, selected-period count, and year-over-year change.
- Add a dedicated trend comparison for monthly and annual movement.
- Add a map visual to explore the geographic distribution of failed banks.
- Add drill-through from a state to a bank-level detail page.
- Add a dedicated institution profile view for acquiring institutions.
- Add validated DAX measures for year-over-year change and cumulative counts, after confirming the date model.
- Add report tooltips that explain the selected period, state, or acquiring institution.

---

## Repository Contents

```text
.
├── FDIC Data LWTN.pbix   # Power BI report
└── README.md             # Project documentation
```

## Notes

This README documents the report structure and visual field usage identified in the supplied PBIX. It intentionally avoids assigning business meaning to fields or claiming calculations, transformations, data sources, or features that could not be verified from the report definition.
