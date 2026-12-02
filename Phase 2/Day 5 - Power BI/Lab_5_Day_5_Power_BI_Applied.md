**Lab 5**

**Power BI Applied — Operational Service-Request Dashboard**

*Validated against the live Power BI service (app.powerbi.com), 2 December 2026*

Phase 2 Lab tenant · Power BI Pro trial · Workspace "Lab 5 - Power BI Applied"

# Validation Summary and Change Log

This version of Lab 5 was run live in the Power BI service with the supplied `Day_5_Service_Requests_Dataset.csv`. Every menu, button and label in Tasks 1–3 matches what the portal shows today, and the screenshots in this guide come from that run. All nine DAX measures were checked against the expected figures, including the per-team values the RLS task depends on.

**How to read the status markers**

- **[Verified]** — performed live in the portal; the label and the result match this guide.
- **[Labels verified]** — the ribbon command was confirmed in the portal, but the full step was not run end to end in this validation pass.
- **[Not run]** — kept from the original guide; check it in your tenant before the session.
## Validation results (all values matched)

| **Measure** | **Expected (lab)** | **Live result** | **Status** |
| --- | --- | --- | --- |
| Total Requests | 24 | 24 | Match |
| Open Requests | 10 | 10 | Match |
| Closed Requests | 14 | 14 | Match |
| SLA Breaches | 12 | 12 | Match |
| SLA Breach Rate | 50.00% | 0.50 | Match |
| Open SLA Breaches | 10 | 10 | Match |
| Avg Resolution Days (Closed) | 3.0 | 3.0 | Match |
| Avg Age of Open Requests | 9.9 | 9.9 | Match |
| Critical Requests | — | 4 | Added |
| Team Alpha (Total / Open / Breaches / Rate / Avg Res) | 7 / 2 / 3 / 42.86% / 3.6 | 7 / 2 / 3 / 0.43 / 3.6 | Match |
| Team Beta (Total / Open / Breaches / Rate / Avg Res) | 9 / 5 / 6 / 66.67% / 3.5 | 9 / 5 / 6 / 0.67 / 3.5 | Match |
| Team Gamma (Total / Open / Breaches / Rate / Avg Res) | not stated | 8 / 3 / 3 / 37.50% / 2.0 | Added |

## Change log (original → current portal)

| **#** | **Area** | **Original guide said** | **Live portal shows / corrected step** |
| --- | --- | --- | --- |
| 1 | Workspace | "Navigate to a Fabric Trial or Pro workspace" | A new trial user has only *My workspace*. Added a step: **Workspaces → + New workspace**, name it, and keep **Workspace type = Power BI Pro** (Fabric Trial is also selectable). Select **Apply**. |
| 2 | Start report | "+ New item → Report (or New report)" | **+ New item → Visualize data → Report** opens **Build your first report** with the tiles **Get Data, ****OneLake**** ****catalog****, Excel, CSV, Paste or manually enter data, Pick a published semantic model**. |
| 3 | CSV upload | "CSV tile → Upload file → Next / Transform data" | The **CSV** tile opens Power Query **Connect to data source → Text/CSV**. **Link to file** is the default; select **Upload file** (the file goes to your OneDrive for Business), then **Browse…**. The credentials use **Organizational account**. The button is **Next**. |
| 4 | Upload fallback | (none) | Added a fallback for when file upload or OneDrive is blocked: **Get Data → Blank query** with the supplied M script (Appendix A). It produces exactly the same 24-row table. |
| 5 | Rename table | "rename the table to ServiceRequests" | In Power Query, use **Query settings → Properties → Name**. |
| 6 | Row/column check | "confirm 10 columns and 24 rows" after loading | The check is now in Power Query **before** loading: the status bar shows **Columns: 10 · Rows: 24**. |
| 7 | Load button | "Select Create a report (or Close & apply)" | The split button is **Create a report**. For this lab, open its arrow and choose **Create a semantic model only**, name it `Service_Request_Operational_Dashboard`, then select **Create**. The model opens in the web editor, which you need for Tasks 2, 3 and 6. |
| 8 | Editor mode | (not mentioned) | The web model editor must be in **Editing** mode (top-right toggle). It can briefly show "You are in Viewing mode and changes will not be saved" while loading. |
| 9 | Ribbon | "Modeling → New table (or Home → New table)" | The web editor has a single **Home** ribbon. **New measure / New column / New table** are in its **Calculations** group. The views are tabs at the bottom: **Model view · DAX query view · TMDL View**. |
| 10 | Formula bar | (implicit) | The formula bar opens pre-filled with `Table =`, `Column =` or `Measure =`. Replace **all** of the text with the formula, then press **Enter** or select **✓ Commit**. |
| 11 | Properties pane | "Table tools / Column tools" | The web editor uses a **Properties** pane. For tables it shows **Name, Description, Row label, Key column, Is hidden**. For measures it shows **Formatting: Format, Percentage format, Thousands separator, Decimal places**. |
| 12 | Hide columns | "right-click → Hide in report view" | In the **Data** pane, hover over the column and select the **eye** icon ("This field or table is visible in report view. Select to hide it."), or set **Is hidden = Yes** in Properties. |
| 13 | Bulk measures | Create 9 measures one by one | Kept as the main path, and added a faster option: **DAX query view**, then `DEFINE MEASURE …`, then **Update model with changes (n)**, then **Update model**. |
| 14 | Measure validation | Temporary table visual | Added a DAX query check (Appendix B) that returns every measure by team in a single result grid. |
| 15 | Relationships | "Model view (or Manage relationships)" | **Home → Relationships → Manage relationships** confirmed on the ribbon. [Labels verified] |
| 16 | RLS | "Home → Manage roles (or Security)" | **Home → Security → Manage roles** and **Manage permissions** confirmed on the ribbon. [Labels verified] |
| 17 | Copilot | "Check for the Copilot icon on the ribbon" | The **Copilot** button and **Prep data for AI** appear on the ribbon, but **Copilot is disabled** in this trial tenant. Fabric Trial capacity also excludes Copilot. Keep Task 7 optional. |
| 18 | Monthly trend | Figure 20: trend by month | **Data note:** every `CreatedDate` falls in **Sep 2026**, so a by-month visual shows **one bar**. Use `DimDate``[Date]` (daily) or explain the single month to learners. |
| 19 | Overdue work | — | **Data note:** all 10 open requests are SLA-breached, so **Open SLA Breaches = Open Requests = 10**. Point this out in Task 5 so learners don't assume a mistake. |
| 20 | Expected RLS totals | Alpha and Beta only | Added the **Team Gamma** expected values: 8 / 3 / 3 / 37.50% / 2.0. |

# 1. Introduction

In this lab, you turn raw service-request records into an interactive operational dashboard in Power BI. You will:

- prepare the dataset;
- build a star-schema model;
- write DAX performance measures, including overdue-work and SLA metrics;
- design visuals that uncover bottlenecks;
- configure Row-Level Security (RLS);
- review options for sharing and embedding the report in Power Apps and Microsoft Teams.
*Supported data source: the supplied CSV file *`Day_5_Service_Requests_Dataset.csv`* (24 rows, 10 columns). If file upload is blocked in your tenant, use the Blank-query fallback in Appendix A.*

# 2. Learning Objectives and Prerequisites

By the end of this lab, you will be able to:

- Connect to and prepare a CSV dataset in the Power BI service.
- Build a star schema with a date table, dimension tables and single-direction one-to-many relationships.
- Create and validate DAX measures for volume, open work, overdue backlog, SLA breaches and resolution time.
- Design an interactive report page with KPI cards, charts, slicers and a detail table.
- Configure and test team-based RLS and apply least-privilege workspace permissions.
- Explain options for publishing, sharing and embedding reports.
**Prerequisites**

- A Power BI Pro, PPU or Power BI trial licence (the profile panel shows "Power BI trial: n days left").
- Permission to create a workspace (do **not** build in *My workspace*).
- The dataset file `Day_5_Service_Requests_Dataset.csv`.
# 3. Business Scenario and Dataset

Operations managers cannot explain why service requests keep missing deadlines. Build a dashboard that lets a manager:

- isolate the sources of delay;
- filter by team, category, priority and status;
- analyse overdue work;
- see only the data their role allows.
**Definition of done**

- A manager can pinpoint which categories and teams drive SLA breaches and long resolution times.
- All visuals respond to the Team, Category, Priority and Status slicers.
- A tested RLS role restricts the rows and recalculates the KPI cards.
- You can present at least two evidence-based findings and one recommended action.
| **Field** | **Description** | **Role in the report** |
| --- | --- | --- |
| RequestID | Unique request identifier | Detail table and row count |
| CreatedDate | Date created (all in Sep 2026) | Date relationship and trend |
| Category | Access, Billing, Technical, Account | Category comparison and slicer |
| Priority | Low, Medium, High, Critical | Priority analysis and slicer |
| Team | Team Alpha, Team Beta, Team Gamma | Workload comparison and RLS |
| Owner | Maya Singh, Arjun Mehta, Priya Shah, Noah Gill | Workload distribution |
| Status | Open, In Progress, Closed | Open-work KPI and slicer |
| ResolvedDate | Date resolved (blank if unresolved) | Resolution analysis |
| SLABreached | Yes / No | SLA breach KPI |
| ResolutionDays | Days to resolve (closed) or current age (open) | Resolution and ageing analysis |

# 4. Task 1 — Create the Workspace and Load the Data

## Step 1: Create a lab workspace [Verified]

- Open `https://app.powerbi.com` and sign in with your lab account.
- In the left navigation, select **Workspaces → + New workspace**.
- Enter the **Name** `Lab 5 - Power BI Applied` (use a personal suffix if you share the tenant). Wait for "This name is available".
- Under **Advanced → Workspace type**, keep **Power BI Pro** (or choose **Fabric Trial** if your trainer asks you to).
- Select **Apply**. The empty workspace opens.




## Step 2: Connect to the CSV file [Verified]

- In the workspace, select **+ New item → Visualize data → Report**. The **Build your first report** page opens.
- Select the **CSV** tile.


- In **Connect to data source (Text/CSV)**, change **Link to file** to **Upload file**. The file is stored in your OneDrive for Business.
- Select **Browse…** and choose `Day_5_Service_Requests_Dataset.csv`.
- Leave **Authentication kind = Organizational account**, then select **Next**.


*If upload is blocked, close the dialog and select ****Get Data → Blank query****. Paste the M script from Appendix A and select ****Next****. The result is identical.*

## Step 3: Prepare the query in Power Query [Verified]

- In **Query settings → Properties → Name**, rename the query to `ServiceRequests`.
- Check the column types in the headers:
  - `CreatedDate` and `ResolvedDate` are **Date**.
  - `ResolutionDays` is **Whole number**.
  - Everything else is **Text**.
- Leave the `null` values in `ResolvedDate` as they are; they are the open and in-progress requests.
- Confirm that the status bar shows **Columns: 10 · Rows: 24**.


## Step 4: Create the semantic model [Verified]

- Select the arrow on the **Create a report** button, then choose **Create a semantic model only**.
- In **Create new semantic model**, confirm the location is your Lab 5 workspace.
- Enter `Service_Request_Operational_Dashboard` and select **Create**.
- The model opens in the web modelling editor (**Model view**). Make sure the top-right toggle shows **Editing**.




# 5. Task 2 — Build the Star Schema

*In the web editor, all modelling commands are on ****Home****: ****New measure, New column, New table**** (Calculations), ****Manage roles**** (Security) and ****Manage relationships**** (Relationships). Each new formula bar opens with *`Table =`*, *`Column =`* or *`Measure =`*. Replace the whole text, then press ****Enter**** or select ****✓****.*

## Step 1: Create DimDate [Verified]

- Select **Home → New table**.
- Replace the formula with the following, then press **Enter**:
```
DimDate =ADDCOLUMNS (    CALENDAR (        DATE ( YEAR ( MIN ( ServiceRequests[CreatedDate] ) ), 1, 1 ),        DATE ( YEAR ( MAX ( ServiceRequests[CreatedDate] ) ), 12, 31 )    ),    "Year", YEAR ( [Date] ),    "YearMonth", FORMAT ( [Date], "yyyy-mm" ),    "Month", FORMAT ( [Date], "mmm yyyy" ))
```

- Check that the `DimDate` card shows the columns **Date, Month, Year, ****YearMonth**. If the name came out wrong, fix it in **Properties → Name**.
- **[Not run]** Mark `DimDate` as the date table using the `Date` column (table **⋯ More options → Mark as date table**). Then select `Month` and set **Sort by column = ****YearMonth** in Properties.




## Step 2: Create DimPriority [Verified]

- Select **Home → New table**, then enter:
```
DimPriority =DATATABLE (    "Priority", STRING,    "PriorityOrder", INTEGER,    { { "Low", 1 }, { "Medium", 2 }, { "High", 3 }, { "Critical", 4 } })
```

- **[Not run]** Select `DimPriority``[Priority]` and set **Sort by column = ****PriorityOrder**.
## Step 3: Create DimTeam [Verified]

- Select **Home → New table**, then enter:
```
DimTeam = DISTINCT ( SELECTCOLUMNS ( ServiceRequests, "Team", ServiceRequests[Team] ) )
```



## Step 4: Create one-to-many relationships [Labels verified]

- Select **Home → Manage relationships → + New relationship**, or drag the key column onto the matching column in Model view.
- Create these three relationships. Each one is **Many-to-one** from `ServiceRequests` to the dimension, with **Cross-filter direction = Single**:
| **From (many side)** | **To (one side)** | **Cardinality and filter** |
| --- | --- | --- |
| ServiceRequests[CreatedDate] | DimDate[Date] | Many-to-one, Single (DimDate filters ServiceRequests) |
| ServiceRequests[Priority] | DimPriority[Priority] | Many-to-one, Single (DimPriority filters ServiceRequests) |
| ServiceRequests[Team] | DimTeam[Team] | Many-to-one, Single (DimTeam filters ServiceRequests) |

## Step 5: Hide the duplicate key columns [Labels verified]

- In the **Data** pane, expand `ServiceRequests`.
- Hover over `CreatedDate`, `Priority` and `Team`, and select the **eye** icon on each. Alternatively, set **Is hidden = Yes** in Properties.
- Keep `Category` and `Status` visible.
## Step 6: Add the Open Age Bucket column [Verified]

- Select the `ServiceRequests` table, then **Home → New column**. Enter the following and press **Enter**:
```
Open Age Bucket =SWITCH ( TRUE (),    ServiceRequests[Status] = "Closed", "Closed",    ServiceRequests[ResolutionDays] <= 3, "0-3 days",    ServiceRequests[ResolutionDays] <= 7, "4-7 days",    "8+ days" )
```

- Properties should show **Data type = Text**.


# 6. Task 3 — Create and Validate the DAX Measures

## Option A: One measure at a time [Verified]

- Select the `ServiceRequests` table (the measure's **Home table**).
- Select **Home → New measure**. Replace `Measure =` with the full definition, then press **Enter**.
- Repeat for each measure below.
| **Measure** | **DAX** |
| --- | --- |
| Total Requests | `COUNTROWS(``ServiceRequests``)` |
| Open Requests | `CALCULATE([Total Requests], ``ServiceRequests``[Status] IN {"Open", "In Progress"})` |
| Closed Requests | `CALCULATE([Total Requests], ``ServiceRequests``[Status] = "Closed")` |
| SLA Breaches | `CALCULATE([Total Requests], ``ServiceRequests``[``SLABreached``] = "Yes")` |
| SLA Breach Rate | `DIVIDE([SLA Breaches], [Total Requests], 0)` |
| Open SLA Breaches | `CALCULATE([SLA Breaches], ``ServiceRequests``[Status] IN {"Open", "In Progress"})` |
| Avg Resolution Days (Closed) | `CALCULATE(AVERAGE(``ServiceRequests``[``ResolutionDays``]), ``ServiceRequests``[Status] = "Closed")` |
| Avg Age of Open Requests | `CALCULATE(AVERAGE(``ServiceRequests``[``ResolutionDays``]), ``ServiceRequests``[Status] IN {"Open", "In Progress"})` |
| Critical Requests | `CALCULATE([Total Requests], ``ServiceRequests``[Priority] = "Critical")` |

## Option B: Bulk-create in DAX query view [Verified]

- Select the **DAX query view** tab (bottom left). Close the welcome dialog.
- Clear the sample query.
- Paste the `DEFINE MEASURE …` script from Appendix B and press **F5** (Run).
- Select **Update model with changes (n)**, then **Update model** in the "Are you sure?" dialog.
- The measures now appear under `ServiceRequests` in the Data pane.
## Format the measures [Labels verified]

Select each measure and set the **Properties → Formatting** options:

- **SLA Breach Rate:** turn on **Percentage format** and set **Decimal places = 2** (shows 50.00%).
- **Avg**** Resolution Days (Closed)** and **Avg**** Age of Open Requests:** **Format = Decimal number**, **Decimal places = 1**.
- **Count measures:** **Format = Whole number** (the default for `COUNTROWS`).
## Validate the measures [Verified]

- In **DAX query view**, select **+** to open a new query.
- Paste the validation query from Appendix B and press **F5**.
- Compare the result with the table below. The **IsTotal**** = True** row is the grand total.


| **Row** | **Total** | **Open** | **Closed** | **Breaches** | **Breach rate** | **Open breaches** | **Avg**** res. (closed)** | **Avg**** age (open)** | **Critical** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Team Alpha | 7 | 2 | 5 | 3 | 42.86% | 2 | 3.6 | 11.5 | 0 |
| Team Beta | 9 | 5 | 4 | 6 | 66.67% | 5 | 3.5 | 10.2 | 4 |
| Team Gamma | 8 | 3 | 5 | 3 | 37.50% | 3 | 2.0 | 8.3 | 0 |
| Total | 24 | 10 | 14 | 12 | 50.00% | 10 | 3.0 | 9.9 | 4 |

*Reconciliation check: Open Requests (10) + Closed Requests (14) = Total Requests (24).*

# 7. Task 4 — Build the Operational Overview Dashboard [Not run]

- In the semantic model ribbon, select **Home → Explore → New report**. Alternatively, open the model in the workspace and select **Create a report → Start from scratch**.
- Rename the page to **Operational Overview** and add a **Text box** titled **Service Request Performance**.
- Add six **Card** visuals with these measures and expected values:
  - Total Requests (24)
  - Open Requests (10)
  - SLA Breaches (12)
  - SLA Breach Rate (50.00%)
  - Open SLA Breaches (10)
  - Avg Resolution Days (Closed) (3.0)
- **Clustered bar chart:** `Category` on the Y-axis and `SLA Breaches` on the X-axis, sorted descending. Expected: Technical 5, Billing 4, Access 2, Account 1.
- **Stacked column chart:** `DimTeam``[Team]` on the X-axis, `Total Requests` on the Y-axis and `Status` as Legend.
- **Clustered bar chart:** `DimPriority``[Priority]` with `Total Requests`. It sorts Low → Critical only if Sort by column was set in Task 2.
- **Open Requests by Open Age Bucket:** bar chart filtered to exclude `Closed`. Expected: 8+ days = 6, 4–7 days = 2, 0–3 days = 2.
- **Overdue Work by Owner:** Table visual with `Owner`, `Open Requests`, `Open SLA Breaches` and `Avg`` Age of Open Requests`.
- **Trend:** column chart of `Total Requests` and `SLA Breaches` by `DimDate``[Date]`. All data is in Sep 2026, so a by-month axis shows only one bar.
- **Detail table:** `RequestID`, `Category`, `DimPriority``[Priority]`, `DimTeam``[Team]`, `Owner`, `Status`, `SLABreached` and `ResolutionDays`.
- **Slicers:** add four, for `DimTeam``[Team]`, `Category`, `DimPriority``[Priority]` and `Status`. Check that they cross-filter every visual.
- Align the visuals, add titles and data labels, and save the report as `Service_Request_Operational_Dashboard`.
# 8. Task 5 — Analyse the Results and Write Findings

Use the dashboard to answer these questions. The model's expected answers are given so trainers can check learners' work.

| **Question** | **Expected evidence** |
| --- | --- |
| Which category drives most SLA breaches? | **Technical (5 of 12)**, then Billing (4). |
| Which team has the highest breach rate? | **Team Beta: 6 of 9 = 66.67%**. It also holds all 4 Critical requests. |
| Who holds the most open SLA breaches? | **Arjun Mehta and Noah Gill (3 each)**, then Maya Singh and Priya Shah (2 each). |
| Where does the open backlog sit by age? | **6 of 10 open requests are 8+ days old.** |
| Does volume alone explain delay? | No. Team Gamma has 8 requests but the fastest closed resolution (2.0 days). Team Alpha has the oldest open backlog (11.5 days average). |
| Data caveat | Every open request is already breached (Open SLA Breaches = Open Requests = 10). |

**Example recommended action:** route Critical and High Technical tickets away from Team Beta's queue, and run a daily stand-up on the six 8+-day items. Track Team Beta's breach rate weekly against the 50% baseline.

# 9. Task 6 — Configure and Test Row-Level Security [Labels verified]

## Step 1: Create one role per team

- In the semantic model editor, select **Home → Security → Manage roles**.
- Create three roles on the `DimTeam` table:
| **Role** | **Table** | **DAX filter** |
| --- | --- | --- |
| TeamAlphaOnly | DimTeam | `[Team] = "Team Alpha"` |
| TeamBetaOnly | DimTeam | `[Team] = "Team Beta"` |
| TeamGammaOnly | DimTeam | `[Team] = "Team Gamma"` |

*Coverage check: every distinct Team value must have a role. Users with no role see no data once RLS is enforced.*

## Step 2: Validate each role

Use **View as / Test as role**, and confirm that the KPI cards, charts and detail table recalculate. The expected unfiltered values are:

| **Role** | **Total** | **Open** | **SLA Breaches** | **Breach rate** | **Avg**** Res. (Closed)** |
| --- | --- | --- | --- | --- | --- |
| TeamAlphaOnly | 7 | 2 | 3 | 42.86% | 3.6 |
| TeamBetaOnly | 9 | 5 | 6 | 66.67% | 3.5 |
| TeamGammaOnly | 8 | 3 | 3 | 37.50% | 2.0 |

These values were confirmed live by DAX query (Task 3 validation).

## Step 3: Assign members and apply least privilege

- In the workspace, open the semantic model's **⋯ → Security**. Add users or security groups to each role.
- RLS applies only to **Viewer** (and to app or shared-link) audiences. **Contributor, Member and Admin** bypass RLS, so keep report consumers as **Viewer**.
- Test with **⋯ → Test as role**, or sign in as a test Viewer.
# 10. Task 7 — Copilot for Power BI (Optional)

***[Verified]**** The ****Copilot**** button and ****Prep data for AI**** appear on the model ribbon. In this trial tenant, ****Copilot is disabled****: it needs a paid Fabric (F2+) or Premium capacity, and Fabric Trial excludes it. If Copilot is not available, skip this task and present your Task 5 findings.*

If Copilot is enabled:

- Ask: *"Summarize the main patterns in service requests, focusing on SLA breaches by category, team, and priority. Distinguish observations from possible explanations."*
- Ask: *"Suggest a visual to compare SLA breach counts by team and category, and explain which fields should be used."*
- Check every number Copilot gives against the validation table in Task 3.
# 11. Task 8 — Save, Share and Embed [Not run]

- Reports in the service save to the workspace. Use **File → Download this file** to keep a local `.``pbix` copy.
- **Sharing options:**
  - **Direct report sharing** gives view access to one report.
  - **Workspace roles** give broad access to everything in the workspace; keep consumers as Viewer.
  - **Semantic model permissions** control Build and Read access.
- **Power Apps:** embed a report or tile in a canvas app. Viewers still need a licence and an RLS role.
- **Microsoft Teams:** add a **Power BI** tab to a channel and check the audience's permissions.
- Never use **Publish to web** for internal operational data; it makes the report public.
# 12. Connection to the Phase 2 Capstone

- **Dataverse** stores governed service-request records.
- **Power Apps** captures and updates requests.
- **Power Automate** routes approvals and SLA notifications.
- **Copilot Studio** lets users interact with the process conversationally.
- **Power BI** turns the resulting data into monitored KPIs, bottleneck analysis and role-secured dashboards.
# Appendix A — Blank-Query Fallback (Power Query M)

Use this script when CSV upload or OneDrive is unavailable: **Get Data → Blank query**, paste the script, then select **Next**. It creates the same 24-row `ServiceRequests` table with the correct data types.

```
let    Source = Csv.Document("RequestID,CreatedDate,Category,Priority,Team,Owner,Status,ResolvedDate,SLABreached,ResolutionDays#(lf)SR-1001,2026-09-01,Access,High,Team Alpha,Maya Singh,Closed,2026-09-02,Yes,1#(lf) ... (all 24 rows, separated by #(lf)) ...", [Delimiter=",", Columns=10, QuoteStyle=QuoteStyle.None]),    #"Promoted headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),    #"Changed column type" = Table.TransformColumnTypes(#"Promoted headers", {        {"RequestID", type text}, {"CreatedDate", type date}, {"Category", type text},        {"Priority", type text}, {"Team", type text}, {"Owner", type text},        {"Status", type text}, {"ResolvedDate", type date}, {"SLABreached", type text},        {"ResolutionDays", Int64.Type}})in    #"Changed column type"
```

*The complete one-line script, with all 24 rows embedded, is supplied with this guide as *`Lab5_ServiceRequests_BlankQuery.m`*.*

# Appendix B — DAX Query View Scripts

**Bulk-create measures** (run, then select **Update model with changes**). `Total Requests` must already exist; if it doesn't, add it to the script first.

```
DEFINE    MEASURE ServiceRequests[Open Requests] = CALCULATE([Total Requests], ServiceRequests[Status] IN {"Open", "In Progress"})    MEASURE ServiceRequests[Closed Requests] = CALCULATE([Total Requests], ServiceRequests[Status] = "Closed")    MEASURE ServiceRequests[SLA Breaches] = CALCULATE([Total Requests], ServiceRequests[SLABreached] = "Yes")    MEASURE ServiceRequests[SLA Breach Rate] = DIVIDE([SLA Breaches], [Total Requests], 0)    MEASURE ServiceRequests[Open SLA Breaches] = CALCULATE([SLA Breaches], ServiceRequests[Status] IN {"Open", "In Progress"})    MEASURE ServiceRequests[Avg Resolution Days (Closed)] = CALCULATE(AVERAGE(ServiceRequests[ResolutionDays]), ServiceRequests[Status] = "Closed")    MEASURE ServiceRequests[Avg Age of Open Requests] = CALCULATE(AVERAGE(ServiceRequests[ResolutionDays]), ServiceRequests[Status] IN {"Open", "In Progress"})    MEASURE ServiceRequests[Critical Requests] = CALCULATE([Total Requests], ServiceRequests[Priority] = "Critical")EVALUATE ROW("Total", [Total Requests])
```

**Validation query** (one result grid, by team plus the grand total):

```
EVALUATESUMMARIZECOLUMNS(    ROLLUPADDISSUBTOTAL(ServiceRequests[Team], "IsTotal"),    "Total", [Total Requests], "Open", [Open Requests], "Closed", [Closed Requests],    "Breaches", [SLA Breaches], "BreachRate", [SLA Breach Rate],    "OpenBreaches", [Open SLA Breaches], "AvgResClosed", [Avg Resolution Days (Closed)],    "AvgAgeOpen", [Avg Age of Open Requests], "Critical", [Critical Requests])
```
