# Lab 5: Power BI Applied — Building an Interactive Operational Service-Request Dashboard

# 1. Introduction

In this lab, you will transform raw service-request records into an interactive operational dashboard in Power BI. You will prepare the dataset, build a star-schema data model with relationships, write DAX performance measures (including overdue-work and SLA metrics), design visuals that uncover bottlenecks and workload imbalances, configure Row-Level Security (RLS), and review options for sharing and embedding reports in Power Apps and Microsoft Teams.

Where Copilot for Power BI is enabled in your tenant, you may also use it to accelerate report creation and summarize insights—always validating AI-generated outputs against your model measures.

> **Supported Data Sources:** This lab uses the supplied CSV file (`Day_5_Service_Requests_Dataset.csv`) by default. An optional standalone Dataverse solution path is discussed in Task 8.

# 2. Learning Objectives

By the end of this lab, you will be able to:

- Connect to and prepare a CSV dataset (or Dataverse table) in Power BI.
- Build a clean star-schema data model with a date table, dimension tables, and single-direction one-to-many relationships.
- Create DAX measures for request volume, open work, overdue backlog, SLA breaches, and average resolution time.
- Design an interactive report page with KPI cards, bar/column charts, trend visuals, slicers, and a detail table.
- Configure and test team-based Row-Level Security (RLS) roles and apply least-privilege workspace permissions.
- Use Copilot for Power BI (when available) and validate its outputs against grounded report metrics.
- Explain options for publishing, sharing, and embedding Power BI reports in Power Apps and Microsoft Teams.

# 3. Prerequisites

Before starting this lab, ensure you have:

- Completed **Phase 1 (Foundation & Quick Wins)** or equivalent Power BI experience.
- Basic familiarity with Power BI reports and structured tabular data.
- Access to **Power BI in the browser** (a Fabric Trial or Pro workspace—not *My workspace*) and/or **Power BI Desktop**.
- Access to the Power Platform training environment (if using Dataverse, Power Apps, or Microsoft Teams).
- Downloaded the accompanying dataset file: `Day_5_Service_Requests_Dataset.csv`.

# 4. Business Scenario & Success Criteria

Operations managers cannot explain why service requests keep missing deadlines. The operations team tracks request volumes, categories, priorities, owners, resolution times, and SLA breaches, but existing static reports do not let managers isolate bottlenecks.

**Your goal:** Build an interactive operational performance dashboard that enables a manager to identify the main sources of delay, filter performance by team, category, priority, or status, analyze overdue work and workload distribution, and view only the data permitted by their role.

**Expected Business Proof (Definition of Done):**

- A manager can pinpoint which categories and teams drive SLA breaches and long resolution times.
- All visuals respond dynamically to slicers for Team, Category, Priority, and Status.
- A tested RLS role restricts visible rows—and recalculates KPI cards—for the intended audience.
- You can present at least **two evidence-based findings** and **one recommended action**.

# 5. Dataset Overview

The practice dataset (`Day_5_Service_Requests_Dataset.csv`) contains **24 sample service requests** across **10 columns**:

| Field | Description | Role in the Report |
| :--- | :--- | :--- |
| **RequestID** | Unique request identifier | Detail table and row count |
| **CreatedDate** | Date the request was created | Date relationship and trend analysis |
| **Category** | Access, Billing, Technical, or Account | Category comparison and slicer |
| **Priority** | Low, Medium, High, or Critical | Priority analysis and slicer |
| **Team** | Owning operations team (Alpha, Beta, Gamma) | Workload comparison and RLS |
| **Owner** | Person assigned to the request | Workload distribution |
| **Status** | Open, In Progress, or Closed | Open-work KPI and slicer |
| **ResolvedDate** | Date resolved (blank if unresolved) | Resolution analysis |
| **SLABreached** | Yes/No indicator | SLA breach KPI and filtering |
| **ResolutionDays** | Days to resolve (closed) or current age (open) | Resolution-time and aging analysis |

# 6. Lab Tasks

## 6.1 Task 1 — Load and Prepare the Data

> **Environment Note:** Steps and screenshots in this guide follow **Power BI in the browser** (Microsoft Fabric Trial or Pro workspace). If you are working in Power BI Desktop, use **Home → Get data → Text/CSV → Transform Data**.

1. Open Power BI in your browser (`app.powerbi.com`) and navigate to a **Fabric Trial** or **Pro** workspace (do **not** use *My workspace*).
2. Select **+ New item → Report** (or **New report**), choose the **CSV** (**Text/CSV**) tile, select **Upload file** to upload `Day_5_Service_Requests_Dataset.csv`, and click **Next / Transform data**.

![Figure 1: Connecting and uploading Day_5_Service_Requests_Dataset.csv in Power BI.](./images/image3.png)

3. In Power Query, rename the table to `ServiceRequests`.
4. Verify all column data types (dates as Date, `ResolutionDays` as Whole Number, text fields as Text). Leave null `ResolvedDate` values as they are—they represent open or in-progress requests.
5. Inspect the `Team` column and note the three distinct values: **Team Alpha**, **Team Beta**, and **Team Gamma**.
6. Select **Create a report** (or **Close & apply** in Desktop) and confirm the loaded table has **10 columns** and **24 rows**.

## 6.2 Task 2 — Build the Star-Schema Data Model and Relationships

A single flat table works for quick exploration, but production models separate numeric facts from descriptive dimensions. In this task, you create three dimension tables (`DimDate`, `DimPriority`, `DimTeam`), relate them to `ServiceRequests`, and add an aging bucket column.

### Step 1: Create the Date Dimension (`DimDate`)

In the semantic model editor, select **Modeling → New table** (or **Home → New table** in the web model view) and enter:

```dax
DimDate =
ADDCOLUMNS (
    CALENDAR (
        DATE ( YEAR ( MIN ( ServiceRequests[CreatedDate] ) ), 1, 1 ),
        DATE ( YEAR ( MAX ( ServiceRequests[CreatedDate] ) ), 12, 31 )
    ),
    "Year", YEAR ( [Date] ),
    "YearMonth", FORMAT ( [Date], "yyyy-mm" ),
    "Month", FORMAT ( [Date], "mmm yyyy" )
)
```

With `DimDate` selected:

- Open **Table tools → Mark as date table** and choose the `Date` column.
- Select the `Month` column and set **Column tools → Sort by column → YearMonth** so months sort chronologically rather than alphabetically.

![Figure 2: Creating and configuring the DimDate table.](./images/image32.png)

### Step 2: Create the Priority Dimension (`DimPriority`)

Create a custom sort table so priorities appear in logical severity order (**Low → Medium → High → Critical**) instead of alphabetically. Select **New table** and enter:

```dax
DimPriority =
DATATABLE (
    "Priority", STRING,
    "PriorityOrder", INTEGER,
    {
        { "Low", 1 },
        { "Medium", 2 },
        { "High", 3 },
        { "Critical", 4 }
    }
)
```

Select the `Priority` column and set **Sort by column → PriorityOrder** in the Properties pane (or **Column tools**).

![Figure 3: Creating DimPriority and sorting Priority by PriorityOrder.](./images/image18.png)

### Step 3: Create the Team Dimension (`DimTeam`)

Select **New table** and enter:

```dax
DimTeam =
DISTINCT ( SELECTCOLUMNS ( ServiceRequests, "Team", ServiceRequests[Team] ) )
```

![Figure 4: Creating the DimTeam dimension table.](./images/image11.png)

### Step 4: Create One-to-Many Relationships

Open **Model view** (or **Manage relationships**) and create the following three **one-to-many** relationships, ensuring the **one (1)** side is on the dimension table and the **single** cross-filter direction flows from the dimension to `ServiceRequests`:

| From (One Side) | To (Many Side) | Cardinality & Filter Direction |
| :--- | :--- | :--- |
| `DimDate[Date]` | `ServiceRequests[CreatedDate]` | One-to-many (Single: `DimDate` → `ServiceRequests`) |
| `DimPriority[Priority]` | `ServiceRequests[Priority]` | One-to-many (Single: `DimPriority` → `ServiceRequests`) |
| `DimTeam[Team]` | `ServiceRequests[Team]` | One-to-many (Single: `DimTeam` → `ServiceRequests`) |

![Figure 5: Managing one-to-many relationships between dimensions and ServiceRequests.](./images/image2.png)

### Step 5: Hide Duplicate Foreign-Key Columns

In **Model view**, hide the fact-table columns `ServiceRequests[CreatedDate]`, `ServiceRequests[Priority]`, and `ServiceRequests[Team]` from Report view (right-click → **Hide in report view**, or toggle **Is hidden** in Properties). This ensures report authors and visuals always use the dimension columns (`DimDate`, `DimPriority`, `DimTeam`). Keep `Category` and `Status` visible on `ServiceRequests`.

![Figure 6: Hiding duplicate columns on ServiceRequests in Model view.](./images/image7.png)

### Step 6: Add an Open-Age Bucket Column

Select `ServiceRequests`, choose **New column**, and enter:

```dax
Open Age Bucket =
SWITCH (
    TRUE (),
    ServiceRequests[Status] = "Closed", "Closed",
    ServiceRequests[ResolutionDays] <= 3, "0-3 days",
    ServiceRequests[ResolutionDays] <= 7, "4-7 days",
    "8+ days"
)
```

![Figure 7: Adding the Open Age Bucket calculated column to ServiceRequests.](./images/image14.png)

## 6.3 Task 3 — Create and Validate Core DAX Measures

Select the `ServiceRequests` table and choose **New measure** for each of the 9 measures below:

| Measure Name | DAX Formula | Business Purpose |
| :--- | :--- | :--- |
| **Total Requests** | `Total Requests = COUNTROWS(ServiceRequests)` | Total request volume |
| **Open Requests** | `Open Requests = CALCULATE([Total Requests], ServiceRequests[Status] IN {"Open", "In Progress"})` | Active unresolved workload |
| **Closed Requests** | `Closed Requests = CALCULATE([Total Requests], ServiceRequests[Status] = "Closed")` | Completed workload |
| **SLA Breaches** | `SLA Breaches = CALCULATE([Total Requests], ServiceRequests[SLABreached] = "Yes")` | Total breached requests |
| **SLA Breach Rate** | `SLA Breach Rate = DIVIDE([SLA Breaches], [Total Requests], 0)` | Share of requests breaching SLA |
| **Open SLA Breaches** | `Open SLA Breaches = CALCULATE([SLA Breaches], ServiceRequests[Status] IN {"Open", "In Progress"})` | Overdue work still unresolved |
| **Avg Resolution Days (Closed)** | `Avg Resolution Days (Closed) = CALCULATE(AVERAGE(ServiceRequests[ResolutionDays]), ServiceRequests[Status] = "Closed")` | True resolution speed |
| **Avg Age of Open Requests** | `Avg Age of Open Requests = CALCULATE(AVERAGE(ServiceRequests[ResolutionDays]), ServiceRequests[Status] IN {"Open", "In Progress"})` | Backlog aging |
| **Critical Requests** | `Critical Requests = CALCULATE([Total Requests], ServiceRequests[Priority] = "Critical")` | Urgent workload count |

![Figure 8: Creating core DAX measures in the ServiceRequests table.](./images/image21.png)

### Format the Measures

Select each measure and apply number formatting in **Measure tools → Format** (or the Properties pane):

- **SLA Breach Rate:** Percentage, `2` decimal places (e.g., `50.00%`).
- **Avg Resolution Days (Closed)** and **Avg Age of Open Requests:** Decimal number, `1` decimal place (e.g., `3.0`, `9.9`).
- **All count measures:** Whole number.

![Figure 9: Formatting SLA Breach Rate as a percentage.](./images/image15.png)

### Validate the Measures

1. On a blank report page, add a temporary **Table** visual (or individual **Card** visuals) displaying all 9 measures so you can inspect every value at once.

![Figure 10: Temporary validation table showing all 9 calculated measures.](./images/image28.png)

2. Add a **Status** slicer and select individual values (e.g., `Open`, `In Progress`, `Closed`) to confirm the measures recalculate dynamically.

![Figure 11: Testing dynamic measure recalculation with a Status slicer.](./images/image12.png)

3. Verify the reconciliation check: **Open Requests (`10`) + Closed Requests (`14`) = Total Requests (`24`)**.

![Figure 12: Confirming Open Requests (10) + Closed Requests (14) equals Total Requests (24).](./images/image30.png)

## 6.4 Task 4 — Build the Operational Overview Dashboard

Remove your temporary validation visuals (or start a fresh page) and build the final **Operational Overview** page step by step.

### Step 1: Set Up the Page and Title

Rename the report page to **Operational Overview** and add a **Text box** at the top with a clear title such as **Service Request Performance**.

![Figure 13: Page header and top KPI row layout.](./images/image19.png)

### Step 2: Add KPI Cards

Insert **Card** visuals across the top of the canvas for these six metrics:

- `Total Requests` (`24`)
- `Open Requests` (`10`)
- `SLA Breaches` (`12`)
- `SLA Breach Rate` (`50.00%`)
- `Open SLA Breaches` (`10`)
- `Avg Resolution Days (Closed)` (`3.0`)

![Figure 14: Six KPI cards summarizing overall request and SLA performance.](./images/image23.png)

### Step 3: SLA Breaches by Category

Add a **Clustered bar chart** (`Category` on Y-axis, `SLA Breaches` on X-axis). Sort descending by `SLA Breaches` so the highest-breach category appears at the top.

![Figure 15: Clustered bar chart of SLA Breaches by Category.](./images/image29.png)

### Step 4: Workload by Team and Status

Add a **Stacked column chart** (`DimTeam[Team]` on X-axis, `Total Requests` on Y-axis, `Status` as Legend) to compare total volume and completion mix across teams.

![Figure 16: Stacked column chart of Total Requests by Team and Status.](./images/image22.png)

### Step 5: Requests by Priority

Add a **Clustered bar chart** (`DimPriority[Priority]` on Y-axis, `Total Requests` on X-axis). Because `Priority` is sorted by `PriorityOrder`, values display in **Low → Medium → High → Critical** order.

![Figure 17: Clustered bar chart of Total Requests sorted Low to Critical.](./images/image8.png)

### Step 6: Overdue Work and Aging

Build the overdue-work view using two complementary visuals:

- **Open Requests by Open Age Bucket:** Clustered bar/column chart with `Open Age Bucket` on the axis and `Open Requests` as the value (filter out `Closed` if you only want active aging buckets).
- **Overdue Work by Owner:** Table visual with `Owner`, `Open Requests`, `Open SLA Breaches`, and `Avg Age of Open Requests`.

![Figure 18: Open Requests by Open Age Bucket.](./images/image17.png)

![Figure 19: Overdue Work by Owner table.](./images/image25.png)

### Step 7: Monthly Trend Context

Add a **Clustered column chart** (or line chart) with `DimDate[Month]` on the X-axis and both `Total Requests` and `SLA Breaches` as Y-axis values.

![Figure 20: Monthly trend of Total Requests and SLA Breaches.](./images/image4.png)

### Step 8: Request Detail Table

Add a **Table** visual containing `RequestID`, `Category`, `Priority`, `Team`, `Owner`, `Status`, `SLABreached`, and `ResolutionDays` so managers can drill down to individual tickets.

![Figure 21: Request Details table visual.](./images/image10.png)

### Step 9: Add Interactive Slicers

Add four **Slicer** visuals on the left panel for `DimTeam[Team]`, `ServiceRequests[Category]`, `DimPriority[Priority]`, and `ServiceRequests[Status]`. Confirm that selecting any slicer value cross-filters the KPI cards, charts, and detail table.

![Figure 22: Left-side slicer panel for Team, Category, Priority, and Status.](./images/image31.png)

### Step 10: Polish Layout and Readability

Align all visuals cleanly on the grid (adjusting chart sizes to fit your canvas cleanly), add descriptive chart titles, turn on data labels where they aid quick reading, and inspect the page at **Actual size / Fit to page** to confirm no labels are clipped.

![Figure 23: Completed Operational Overview dashboard page.](./images/image6.png)

## 6.5 Task 5 — Analyse the Results and Write Findings

Use your completed dashboard to answer four operational questions and record evidence-based findings:

1. **Filter to SLA-breached requests:** Filter `SLABreached` to `"Yes"` (using the detail table, a slicer, or the Filters pane) and observe how the KPIs and charts update.

![Figure 24: Dashboard filtered to SLA-breached requests.](./images/image9.png)

2. **Compare categories and teams:** Identify which category and team account for the most SLA breaches. Toggle the **Priority** slicer to check whether that pattern holds across High and Critical requests.

![Figure 25: Comparing SLA breaches across Category, Team, and Priority.](./images/image1.png)

3. **Analyse overdue work:** Identify which team and owner hold the most `Open SLA Breaches`, and which `Open Age Bucket` holds the largest share of the open backlog.

![Figure 26: Inspecting overdue open work and aging buckets.](./images/image27.png)

4. **Inspect workload distribution:** Compare `Total Requests` by team and owner alongside `Avg Resolution Days (Closed)`—do not assume high volume alone explains delays.

![Figure 27: Comparing closed-request resolution speed across teams.](./images/image24.png)

## 6.6 Task 6 — Configure and Test Row-Level Security (RLS)

In this task, you restrict data visibility so each operations team sees only its own service requests.

> **Environment Note:** In the **Power BI browser** semantic model editor, select **Home → Manage roles** (or **Security**). In **Power BI Desktop**, select **Modeling → Manage roles**.

### Step 1: Create One Role per Team

Open **Manage roles** and create three roles on the `DimTeam` table. Because `DimTeam` filters `ServiceRequests` via the one-to-many relationship from Task 2, filtering `DimTeam` automatically filters the entire model:

| Role Name | Target Table | DAX Filter Expression |
| :--- | :--- | :--- |
| `TeamAlphaOnly` | `DimTeam` | `[Team] = "Team Alpha"` |
| `TeamBetaOnly` | `DimTeam` | `[Team] = "Team Beta"` |
| `TeamGammaOnly` | `DimTeam` | `[Team] = "Team Gamma"` |

![Figure 28: Creating the TeamAlphaOnly role on DimTeam.](./images/image20.png)

![Figure 29: Creating the TeamBetaOnly role on DimTeam.](./images/image16.png)

**Coverage Check:** Compare your roles against the distinct `Team` values from Task 1 (`Team Alpha`, `Team Beta`, `Team Gamma`). Every team must have a matching role—users with no assigned role cannot see any data when RLS is enforced.

### Step 2: Validate Roles in the Editor

Select **View as** (under **Modeling** in Desktop or **Home** in the browser editor), choose `TeamAlphaOnly`, and confirm that only Team Alpha rows appear—and that **all KPI cards, charts, and the detail table** recalculate. Repeat for `TeamBetaOnly` and `TeamGammaOnly`.

![Figure 30: Validating the TeamAlphaOnly role with View as.](./images/image26.png)

![Figure 31: Validating TeamBetaOnly role view (with the Closed slicer selected).](./images/image5.png)

> **Expected Unfiltered RLS Totals:** With no slicers selected, `TeamAlphaOnly` displays **Total Requests = 7**, **Open Requests = 2**, **SLA Breaches = 3** (**42.86%**), and **Avg Resolution Days (Closed) = 3.6**. `TeamBetaOnly` displays **Total Requests = 9**, **Open Requests = 5**, **SLA Breaches = 6** (**66.67%**), and **Avg Resolution Days (Closed) = 3.5** *(Figure 31 above shows `TeamBetaOnly` with the **Closed** status slicer active, which narrows `Total Requests` to `1`)*.

### Step 3: Assign Users and Understand Workspace Permissions

Once the report is in the Power BI service, configure role membership and verify least-privilege access:

1. **Assign role members:** Open the workspace, click the **...** menu on the semantic model → **Security**, and add each team's users or security groups to `TeamAlphaOnly`, `TeamBetaOnly`, or `TeamGammaOnly`.
2. **Understand who bypasses RLS:** Review the workspace role behavior below and apply least privilege:

| Workspace Role | RLS Enforced? | Recommended Audience |
| :--- | :---: | :--- |
| **Viewer** (or App / Shared link) | **Yes** | Report consumers and team managers |
| **Contributor / Member / Admin** | **No** (bypasses RLS) | Report authors and workspace administrators only |

3. **Test as an intended viewer:** In the semantic model's **Security** page, select **... → Test as role** for each role (or sign in as a test Viewer account) and verify that KPI cards, charts, and detail rows all reflect only that team's data.

## 6.7 Task 7 — Use Copilot for Power BI (Optional)

If Copilot for Power BI is enabled in your approved training workspace:

1. **Confirm availability:** Check for the **Copilot** icon on the Power BI ribbon. If Copilot is not enabled in your tenant, skip this task and rely on your manual analysis from Task 5.
2. **Request a draft summary:** Try a prompt such as: *"Summarize the main patterns in service requests, focusing on SLA breaches by category, team, and priority. Distinguish observations from possible explanations."*
3. **Request a visual suggestion:** Try a prompt such as: *"Suggest a visual to compare SLA breach counts by team and category, and explain which fields should be used."*
4. **Validate every AI output:** Cross-check every number, filter, and claim against your measures and visuals from Tasks 3–5. Correct unsupported statements before sharing any summary.

## 6.8 Task 8 — Save, Share, and Embed the Report

1. **Save the report:** If working in Power BI Desktop, save the file as `Service_Request_Operational_Dashboard.pbix` in your approved lab folder. If working in the browser, ensure your changes are saved in the workspace (and optionally use **File → Download this file** to keep a local `.pbix` copy).
2. **Publish (if using Desktop):** Choose **Home → Publish** and select your approved Fabric Trial or Pro workspace. (If publishing is restricted by tenant licensing, retain the `.pbix` file and document the limitation.)
3. **Review sharing options:** Distinguish between **direct report sharing** (view-only link to one report), **workspace roles** (broad access to all workspace items; keep consumers as **Viewer** so RLS applies), and **semantic model permissions** (Build/Read access).
4. **Embed in Power Apps:** A Power BI report or tile can be embedded inside a Power Apps canvas app. Viewers still require appropriate Power BI licensing and RLS role assignment.
5. **Share in Microsoft Teams:** Add the report as a **Power BI tab** in a Teams channel or chat where supported, and verify audience permissions before presenting.
6. **Use secure embedding:** Always use organization-authenticated embedding for internal data. **Never** use *Publish to web* for confidential operational data, as it makes the report publicly accessible without authentication.

![Figure 32: Published Service Request Performance report in the Power BI service.](./images/image13.png)

# 7. Connection to the Phase 2 Capstone

This lab completes the reporting and insight layer of the Phase 2 end-to-end solution:

- **Dataverse** stores governed operational service-request records.
- **Power Apps** captures and updates requests in the field.
- **Power Automate** routes approvals and SLA notifications.
- **Copilot Studio** enables conversational interaction with the process.
- **Power BI** turns the resulting operational data into monitored KPIs, bottleneck analysis, and role-secured dashboards.
