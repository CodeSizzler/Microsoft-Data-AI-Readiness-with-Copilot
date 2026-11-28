# Lab 2 — Power Apps

Employee Leave Management: a canvas app on Microsoft Dataverse

Step-by-step lab guide · Estimated time 3 to 3.5 hours

**Companion workbook:** [Lab_2_Data.xlsx](Lab_2_Data.xlsx)

## Contents

| **Part**         | **What you do**                                                         | **Time**  |
|------------------|-------------------------------------------------------------------------|-----------|
| Before you start | Overview, objectives, prerequisites, scenario and how to use this guide | 15 min    |
| A                | Compare canvas and model-driven apps                                    | 10 min    |
| B                | Create the Dataverse table and load sample data (Steps 1–4)             | 30 min    |
| C                | Build the canvas app (Steps 5–11)                                       | 80 min    |
| D                | Explore connectors and other data sources                               | 10 min    |
| E                | Try AI-assisted app building                                            | 15 min    |
| F                | Make the app responsive, publish and share it                           | 20 min    |
| G                | Test the app and record evidence                                        | 15 min    |
| —                | Troubleshooting                                                         | reference |

## How to use this guide

- **Numbered steps** are actions. Do them in order. **Bold** text is
  something you click or select on screen; *italic* text is something
  you type exactly as written.

- **Grey boxes** contain formulas. Copy them exactly, including quotes
  and single quotes. To enter a formula, select the control, choose the
  property in the **property drop-down** at the left of the formula bar
  (for example **OnSelect**), then paste the formula into the formula
  bar to the right of **fx**.

- **✓ You should see** lines tell you what the screen should look like
  after a step. If it does not, stop and fix it before continuing.

- **Checkpoint** boxes at the end of each step list what must work
  before you move on.

- Screenshots come from the instructor's environment. Your environment
  name and schema prefix (for example *cr535\_*) will differ. That is
  expected.

## Where things are in Power Apps Studio

| **Area**           | **Where it is**                                                                                                                           | **What you use it for**                                    |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------|
| Command bar        | Across the top: **Back**, **Insert**, **Add data**, **New screen**, **Theme**, and on the right **Preview (▷)**, **Save** and **Publish** | Adding controls, screens and data; saving and publishing   |
| App authoring menu | Narrow icon strip on the far left: **Tree view**, **Insert (+)**, **Data** (cylinder), **Variables (x)** and more                         | Switching the left pane                                    |
| Tree view          | Left pane, tabs **Screens** and **Components**                                                                                            | Selecting, renaming and reordering screens and controls    |
| Formula bar        | Under the command bar: property drop-down, **fx**, then the formula box                                                                   | Setting properties such as Text, Items, OnSelect           |
| Properties pane    | Right side, tabs **Display** (or **Properties**) and **Advanced**                                                                         | Setting properties without formulas; seeing every property |

## Names used in this lab

Use these names exactly. Formulas in later steps refer to them, and a
formula fails if a name is different.

| **Item**                           | **Name**                                                                         |
|------------------------------------|----------------------------------------------------------------------------------|
| Solution                           | Employee Leave Management Lab                                                    |
| Dataverse table (display / plural) | Leave Request / Leave Requests                                                   |
| App                                | Employee Leave Management                                                        |
| Screens                            | scrHome, scrRequests, scrRequestForm                                             |
| scrHome controls                   | lblHomeTitle, lblTotal, lblPending, lblApproved, btnHomeView, btnHomeNew         |
| scrRequests controls               | txtSearch, ddStatusFilter, galRequests, lblNoResults, btnNewRequest, btnBackHome |
| scrRequestForm controls            | frmLeave, dteStart, dteEnd, btnSave, btnCancel                                   |
| Variable and collection            | varSelectedRequest, colLeaveTypes                                                |

# Project overview

You build a canvas app in Microsoft Power Apps that lets employees
submit leave requests, view their existing requests and track each
request's status. The app stores its data in Microsoft Dataverse. It
gives employees a simple screen to enter leave details, a searchable
list of submitted requests, and a clear view of whether each request is
Pending, Approved or Rejected.

## Introduction

Power Apps is a low-code platform for building business applications
that run in a browser and on mobile devices. It connects to Microsoft
Dataverse, SharePoint, Excel and hundreds of other sources. This module
covers:

- **Canvas vs. model-driven apps:** the two app types, how they differ
  and when to use each.

- **Screens, forms, galleries and navigation:** laying out screens,
  entering and editing data in forms, listing records in galleries and
  moving between screens.

- **Logic with formulas, variables and collections:** Power Fx formulas
  for behaviour, variables for temporary values and collections for
  in-app tables.

- **Connecting to Dataverse and other sources:** adding data sources and
  creating, reading and updating records.

- **AI-assisted app building:** describing an app in natural language
  and reviewing what Copilot generates.

- **Responsive design and sharing:** layouts that adapt to screen size,
  publishing, and sharing with the right data permissions.

## Learning objectives

By the end of this lab, you will be able to:

1.  Explain the difference between canvas and model-driven apps and
    choose the right one.

2.  Build screens, forms, galleries and navigation in a canvas app.

3.  Use formulas, variables and collections.

4.  Connect an app to Dataverse and explain how other data sources are
    added.

5.  Use AI-assisted app building and critically review its output.

6.  Apply responsive design, publish an app and share it with the
    correct data permissions.

7.  Build a working app on a Dataverse table.

## Prerequisites

- Basic computer and browser skills.

- A training account with access to Power Apps and a Power Platform
  environment that has a Dataverse database (the instructor tells you
  which one).

- The **Environment Maker** security role (or higher) in that
  environment, so you can create tables and apps.

- For Part F sharing: one approved test user and a security role that
  grants access to the Leave Request table (supplied by the instructor).

- The workbook **Lab_2_Data.xlsx**, saved to your computer.

> ⚠️ **IMPORTANT:** Use only the training environment and the fictional data in the workbook. Do not enter real employee names, leave reasons or medical information.

## Business scenario

An organisation receives employee leave requests by email and in
spreadsheets. HR staff struggle to keep records consistent, find pending
requests and look up past leave. The organisation wants one Employee
Leave Management app where employees enter leave details, submit
requests and see their request history. Records are stored in Dataverse
so the app always shows the latest saved information.

In this lab a request's status is Pending, Approved or Rejected.
Approval workflows and automatic notifications are future enhancements
(Power Automate is covered in a later lab).

# Part A — Canvas vs. model-driven apps

**Time:** 10 minutes

Read the comparison, then answer the two questions below in your lab
notes.

| **Aspect**      | **Canvas app**                                                                 | **Model-driven app**                                                              |
|-----------------|--------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Design          | You control every screen's layout and user experience.                         | The interface is generated from Dataverse tables, views, forms and relationships. |
| Best fit        | Task-focused, tailored experiences on phones, tablets and the web.             | Structured, data-heavy business processes with many related tables.               |
| Data            | Dataverse plus hundreds of other connectors (SharePoint, SQL, Excel and more). | Dataverse only.                                                                   |
| Effort to build | More design work; full control.                                                | Less design work; standard look.                                                  |
| This lab        | **We build the leave app as a canvas app.**                                    | Consider it when the solution is mainly related tables, standard forms and views. |

1.  Why is a canvas app a good fit for an employee self-service leave
    app?

2.  Name one HR scenario where a model-driven app would be the better
    choice, and say why.

# Part B — Create the Dataverse data model

## Step 1: Select the correct environment

**Time:** 5 minutes

1.  Open **https://make.powerapps.com** and sign in with your training
    account.

2.  At the top right of the page, select the **Environment** selector
    (it shows the current environment's name).

3.  In the **Select environment** pane, select the training environment
    named by the instructor.

![The Select environment pane on the Power Apps home page.](images/image1.png)

**Figure 1.** *The Select environment pane on the Power Apps home page.*

> **✓ You should see:** The environment name at the top right changes to
> the training environment.

4.  In the left navigation, select **Tables**. If you see a list of
    tables, Dataverse is available.

5.  If **Tables** is missing or you see a message that the environment
    has no Dataverse database, **stop and tell the instructor**. Do not
    create a new environment, start a trial or change security roles
    yourself.

## Step 2: Create a solution

**Time:** 5 minutes

A solution keeps everything you build for this lab together (the table
and the app) so it can be exported and moved to another environment
later. Always start from the solution in this lab.

1.  In the left navigation, select **Solutions** (select **More** first
    if you cannot see it).

2.  On the command bar, select **New solution**.

3.  Enter **Display name** *Employee Leave Management Lab*. The **Name**
    fills in automatically. Select the **Publisher** named by the
    instructor. Select **Create**.

4.  Select the solution's display name in the list to open it.

> **✓ You should see:** The empty solution with the **Objects** list
> showing **All (0)**.

## Step 3: Create the Leave Request table

**Time:** 15 minutes

### 3a. Create the table

1.  In the open solution, on the command bar select **New → Table →
    Table (advanced properties)**.

2.  On the **Properties** tab of the **New table** pane, enter:

| **Field**                           | **Value**        |
|-------------------------------------|------------------|
| Display name                        | *Leave Request*  |
| Plural name                         | *Leave Requests* |
| Advanced options → Type             | **Standard**     |
| Advanced options → Record ownership | **User or team** |

3.  Select the **Primary column** tab and change **Display name** to
    *Request Title*.

4.  Select **Save** and wait until the table is created (up to a
    minute).

5.  To check the names, select **Properties** on the table's command
    bar.

![The Edit table pane: Display name Leave Request, Plural name Leave Requests, Primary column Request Title.](images/image2.png)

**Figure 2.** *The Edit table pane: Display name Leave Request, Plural
name Leave Requests, Primary column Request Title.*

> **✓ You should see:** Display name **Leave Request**, Plural name
> **Leave Requests**, Primary column **Request Title**. Select
> **Cancel** to close.

### 3b. Add the columns

On the table's page, under **Schema**, select **Columns**, then **New
column** for each row below. Fill in the fields in the **New column**
pane and select **Save**.

| **Display name** | **Data type**              | **Required**          | **Other settings**                                                                                                |
|------------------|----------------------------|-----------------------|-------------------------------------------------------------------------------------------------------------------|
| Employee Name    | **Single line of text**    | **Business required** | —                                                                                                                 |
| Leave Type       | **Choice**                 | **Business required** | Choices (in this order): *Annual Leave*, *Sick Leave*, *Personal Leave*, *Others*. Use **+ New choice** for each. |
| Start Date       | **Date only**              | **Business required** | Advanced options → **Time zone adjustment** (shown as **Behavior** in some versions): **Date only**               |
| End Date         | **Date only**              | **Business required** | Same as Start Date                                                                                                |
| Reason           | **Multiple lines of text** | Optional              | —                                                                                                                 |
| Status           | **Choice**                 | **Business required** | Choices: *Pending*, *Approved*, *Rejected*. **Default choice: Pending**                                           |

> 📝 **NOTE:** Set the time zone adjustment to **Date only** before saving a date column. Otherwise the app shows dates with a time such as *20/10/2026 05:30*, and the date can shift by a day for users in other time zones. This setting cannot be changed after the column has data.
>
> Choice labels must match the workbook exactly, including spaces and capital letters. The import in Step 4 rejects any label that differs.

1.  After adding all six columns, select **Custom columns** at the top
    of the column list.

![Custom columns on the Leave Request table. Check Data type and Required for each row.](images/image3.png)

**Figure 3.** *Custom columns on the Leave Request table. Check Data
type and Required for each row.*

> **✓ You should see:** Seven columns: Request Title (Primary name
> column), Employee Name, Leave Type, Start Date, End Date, Reason and
> Status. **Required = Yes** for every column except Reason. (In this
> screenshot Status still shows No; yours should show Yes.)

2.  Go back to the solution and select **Publish all customizations**.

## Step 4: Load the sample data

**Time:** 10 minutes

The workbook **Lab_2_Data.xlsx** contains 20 fictional leave requests (8
Pending, 8 Approved, 4 Rejected). Its column headers match the table's
column names.

1.  In the solution, open the **Leave Request** table.

2.  On the command bar, select **Import → Import data from Excel**.

3.  Select **Upload**, choose **Lab_2_Data.xlsx**, and select the
    **Leave Requests** sheet if asked.

4.  On the **Column mapping** step, confirm that all seven columns show
    **Mapped** (Request Title, Employee Name, Leave Type, Start Date,
    End Date, Reason, Status). Fix any row that shows **Unmapped** by
    choosing the matching destination column.

5.  Select **Import** and wait for the import to finish.

6.  On the table page, under **Leave Request columns and data**, select
    **Edit** (or open the table's data view) to see the rows.

![Imported leave requests in the table's data view.](images/image4.png)

**Figure 4.** *Imported leave requests in the table's data view.*

> **✓ You should see:** 20 rows. Leave Type shows only Annual Leave,
> Sick Leave, Personal Leave or Others.

**If import is not available** in your environment, select **New row**
in the data view and enter at least three requests by hand, with
different leave types and statuses.

> ✅ **CHECKPOINT:** The **Leave Request** table exists in your solution with seven columns and at least three rows (20 if imported).

# Part C — Build the canvas app

> ⚠️ **WHY THIS MATTERS:** This lab uses **classic** controls (Text input, Drop down, Vertical gallery, Edit form). The formulas below use classic property names such as **.Text** and **.SelectedDate**. If the **Insert** pane shows two versions of a control, choose the one under **Classic**. Modern controls use different property names and the formulas would fail.

## Step 5: Create the app and connect Dataverse

**Time:** 10 minutes

1.  Return to **Solutions → Employee Leave Management Lab**.

2.  On the command bar, select **New → App → Canvas app**.

3.  In the **Canvas app** dialog, enter **App name** *Employee Leave
    Management*, select **Format: Tablet**, and select **Create**. Power
    Apps Studio opens in a new browser tab.

4.  If a **Welcome to Power Apps Studio** dialog appears, close it.

5.  Rename the first screen: in **Tree view**, select **Screen1**,
    select **…** (More options) → **Rename**, type *scrHome* and press
    **Enter**.

6.  In the app authoring menu on the far left, select **Data** (cylinder
    icon), then **Add data**.

7.  In the search box, type *Leave Requests* and select **Leave
    Requests** under **Tables**. If you are asked to create a Dataverse
    connection, select **Create**.

> **✓ You should see:** A green banner **The data source "Leave
> Requests" was added to your app**, and **Leave Requests** listed in
> the Data pane.

8.  Optional check: in the Data pane, select **…** next to **Leave
    Requests** → **Edit data**.

![Editing the Leave Requests data from inside Power Apps Studio. Select Close when done.](images/image5.png)

**Figure 5.** *Editing the Leave Requests data from inside Power Apps
Studio. Select Close when done.*

9.  On the command bar, select **Save** (disk icon). The first save
    saves the app with the name you entered.

10. Return to the solution browser tab and select **Done** to refresh
    the list.

> **✓ You should see: Employee Leave Management** appears in the
> solution's Objects list as a Canvas app.

## Step 6: Create the screens

**Time:** 10 minutes

1.  On the command bar, select **New screen → Blank**. In Tree view,
    rename it *scrRequests*.

2.  Select **New screen → Blank** again and rename it *scrRequestForm*.

3.  Make sure the screens are in this order in Tree view: **scrHome**,
    **scrRequests**, **scrRequestForm**. To move a screen, select **…**
    → **Move up** or **Move down**. The first screen is the one users
    see when the app opens.

You will add these controls to the screens in Steps 7 to 9. Rename each
control as soon as you insert it (select it in Tree view → **…** →
**Rename**, or double-click its name).

| **Screen**     | **Controls**                                                                     | **Purpose**                                                            |
|----------------|----------------------------------------------------------------------------------|------------------------------------------------------------------------|
| scrHome        | lblHomeTitle, lblTotal, lblPending, lblApproved, btnHomeView, btnHomeNew         | Title, three summary counts, buttons to open the list or a new request |
| scrRequests    | txtSearch, ddStatusFilter, galRequests, lblNoResults, btnNewRequest, btnBackHome | Search, status filter, list of requests                                |
| scrRequestForm | frmLeave (with dteStart and dteEnd inside), btnSave, btnCancel                   | Create or edit one request                                             |

## Step 7: Build the Home dashboard (scrHome)

**Time:** 15 minutes

### 7a. Title and navigation buttons

1.  Select **scrHome** in Tree view.

2.  Select **Insert → Text label**. Rename it *lblHomeTitle*. Set its
    **Text** property to:

```text
"Employee Leave Management"
```

3.  In the **Properties** pane, set **Size** (font size) to *24* and
    **Font weight** to **Semibold**. Drag the label to the top-left of
    the screen and widen it so the title fits on one line.

4.  Select **Insert → Button**. Rename it *btnHomeView*. Set its
    **Text** property to *"View Leave Requests"* and its **OnSelect**
    property to:

```powerfx
Navigate(scrRequests, ScreenTransition.Fade)
```

5.  Insert another **Button**. Rename it *btnHomeNew*. Set **Text** to
    *"New Leave Request"* and **OnSelect** to:

```powerfx
Set(varSelectedRequest, Blank());
NewForm(frmLeave);
Navigate(scrRequestForm, ScreenTransition.Fade)
```

![scrHome with the title and the two buttons. The formula bar shows the button's Text property.](images/image6.png)

**Figure 6.** *scrHome with the title and the two buttons. The formula
bar shows the button's Text property.*

> 📝 **NOTE:** The **btnHomeNew** formula shows a red error until you create **frmLeave** in Step 9. That is expected; it clears itself once frmLeave exists.

### 7b. Summary cards

1.  Select **Insert → Rectangle** (under **Shapes**). Rename it
    *rectTotalCard*. In the Properties pane set **Width** *260*,
    **Height** *110* and a blue **Fill** colour.

2.  Insert a **Text label** on top of the rectangle. Rename it
    *lblTotal*. Set **Color** to white, **Size** to *28*, and **Text**
    to:

```powerfx
CountRows('Leave Requests')
```

3.  Insert another **Text label** under the number with **Text** *"Total
    Requests"* and white colour.

4.  Repeat for a second, orange card (*rectPendingCard*, *lblPending*)
    with this **Text**, and the caption *"Pending Requests"*:

```powerfx
CountIf('Leave Requests', Status = 'Status (Leave Requests)'.Pending)
```

5.  Repeat for a third, green card (*rectApprovedCard*, *lblApproved*)
    with this **Text**, and the caption *"Approved Requests"*:

```powerfx
CountIf('Leave Requests', Status = 'Status (Leave Requests)'.Approved)
```

![Three summary cards on scrHome. The orange rectangle is selected; its Size and Position appear in the Properties pane.](images/image7.png)

**Figure 7.** *Three summary cards on scrHome. The orange rectangle is
selected; its Size and Position appear in the Properties pane.*

![Properties of a card's number label: font size 28, white text.](images/image8.png)

**Figure 8.** *Properties of a card's number label: font size 28, white
text.*

> ⚠️ **WHY THIS MATTERS:** **Typing choice values.** After *Status =* type a single quote and *Status*. IntelliSense lists **'Status (Leave Requests)'**. Type a full stop and choose **Pending**. Always pick choice values from IntelliSense: if your table's generated name differs, IntelliSense shows the correct one.
>
> **Yellow warning triangle.** **CountIf** shows a *delegation warning* because Dataverse cannot count with a condition on the server. Power Apps counts only the first 500 rows locally. That is fine for 20 rows; in production you would use a view, a rollup column or a Power Automate count.

> ✅ **CHECKPOINT:** Select **Preview (▷)** or press **F5**. The cards show **20**, **8** and **8** (or matching numbers for the rows you entered). Press **Esc** to return to the editor.

## Step 8: Build the Requests screen (scrRequests)

**Time:** 20 minutes

### 8a. Search box and status filter

1.  Select **scrRequests** in Tree view.

2.  Select **Insert → Text input** (Classic). Rename it *txtSearch*. Set
    **HintText** to *"Search by title or employee name"* and **Default**
    to *""* (empty). Place it at the top-left.

3.  Select **Insert → Drop down** (Classic). Rename it *ddStatusFilter*
    and place it to the right of txtSearch. Set its **Items** and
    **Default** properties:

| **Property** | **Value**                                    |
|--------------|----------------------------------------------|
| Items        | \["All", "Pending", "Approved", "Rejected"\] |
| Default      | "All"                                        |

### 8b. Gallery

1.  Select **Insert → Vertical gallery** (Classic). When the **Select a
    data source** flyout opens, select **Leave Requests**. Rename the
    gallery *galRequests*.

2.  In the Properties pane, set **Layout** to **Title, subtitle, and
    body**. Resize the gallery to fill most of the screen below the
    search box.

3.  Select the gallery and set its **Items** property to the formula
    below. It filters by status first, then searches the text columns:

```powerfx
Search(
    If(
        ddStatusFilter.Selected.Value = "All",
        'Leave Requests',
        Filter('Leave Requests', Status = Switch(ddStatusFilter.Selected.Value,
            "Pending", 'Status (Leave Requests)'.Pending,
            "Approved", 'Status (Leave Requests)'.Approved,
            'Status (Leave Requests)'.Rejected))
    ),
    txtSearch.Text,
    'Request Title', 'Employee Name'
)
```

4.  Set the three labels inside the **first item** of the gallery
    (select a label in the first row; the others copy it automatically).
    The labels may be named Title1, Subtitle1 and Body1:

| **Label** | **Text property**                                                                                                                 |
|-----------|-----------------------------------------------------------------------------------------------------------------------------------|
| Title1    | ThisItem.'Request Title'                                                                                                          |
| Subtitle1 | ThisItem.'Employee Name' & " · " & Text(ThisItem.'Start Date', "dd mmm yyyy") & " to " & Text(ThisItem.'End Date', "dd mmm yyyy") |
| Body1     | Text(ThisItem.'Leave Type') & " · " & Text(ThisItem.Status)                                                                       |

5.  Select the gallery itself (galRequests in Tree view, not a label)
    and set its **OnSelect** property, so selecting a row opens it in
    the form:

```powerfx
Set(varSelectedRequest, ThisItem);
EditForm(frmLeave);
Navigate(scrRequestForm, ScreenTransition.Fade)
```

![scrRequests with txtSearch, ddStatusFilter (showing All) and galRequests.](images/image9.png)

**Figure 9.** *scrRequests with txtSearch, ddStatusFilter (showing All)
and galRequests.*

> 📝 **NOTE:** **Text()** around a date formats it without the time. **Text()** around a choice column returns its label (for example *Pending*), because a choice value is not plain text.

### 8c. Empty message and buttons

1.  Insert a **Text label** over the middle of the gallery. Rename it
    *lblNoResults*. Set:

| **Property** | **Value**                              |
|--------------|----------------------------------------|
| Text         | "No leave requests match your search." |
| Visible      | CountRows(galRequests.AllItems) = 0    |

2.  Insert a **Button**, rename it *btnNewRequest*, set **Text** to
    *"New Request"* and **OnSelect** to:

```powerfx
Set(varSelectedRequest, Blank());
NewForm(frmLeave);
Navigate(scrRequestForm, ScreenTransition.Fade)
```

3.  Insert a **Button**, rename it *btnBackHome*, set **Text** to
    *"Home"* and **OnSelect** to:

```powerfx
Navigate(scrHome, ScreenTransition.Fade)
```

![Tree view for scrRequests (left) and the gallery in the editor.](images/image10.png)

**Figure 10.** *Tree view for scrRequests (left) and the gallery in the
editor.*

> ✅ **CHECKPOINT:** Preview the app. Type *Sick* in the search box: only Sick leave requests remain. Select **Pending** in the drop-down: only pending requests show. Type *zzz*: the **No leave requests** message appears. Clear the search and set the filter back to **All**.

## Step 9: Configure the request form (scrRequestForm)

**Time:** 25 minutes

### 9a. Insert the form and choose its fields

1.  Select **scrRequestForm** in Tree view, then **Insert → Edit form**.
    Rename the form *frmLeave*.

2.  In the Properties pane, set **Data source** to **Leave Requests**.

3.  Next to **Fields**, select **Edit fields**. In the **Fields** pane,
    remove every field that is not one of the seven lab columns: select
    **…** next to the field → **Remove**. Typical extras are **Status
    Reason**, **Import Sequence Number**, **Record Created On** and
    **Owner**.

![An unwanted field (Import Sequence Number) selected on the form. Remove extras like this from the Fields pane.](images/image11.png)

**Figure 11.** *An unwanted field (Import Sequence Number) selected on
the form. Remove extras like this from the Fields pane.*

4.  If a lab column is missing, select **+ Add field**, tick it and
    select **Add**. Drag fields in the Fields pane into this order:
    Request Title, Employee Name, Leave Type, Start Date, End Date,
    Reason, Status. Close the Fields pane.

5.  In the Properties pane, set **Columns** to *2* so the form fits
    without scrolling.

6.  Set these form properties (select frmLeave, then pick each property
    in the formula bar drop-down):

| **Property** | **Value**          |
|--------------|--------------------|
| DefaultMode  | FormMode.New       |
| Item         | varSelectedRequest |

> **✓ You should see:** Empty, editable fields for the seven columns.
> With DefaultMode = New, the form shows defaults (Status = Pending)
> instead of an existing record.

### 9b. Rename the date pickers

Formulas cannot refer to a field by its label, so you give the date
pickers short names.

1.  In Tree view, expand **frmLeave → Start Date_DataCard1** and select
    the date picker inside it (usually named **DateValue1**). Rename it
    *dteStart*.

2.  Expand **End Date_DataCard1** and rename its date picker (for
    example **DateValue2**) to *dteEnd*.

> **✓ You should see:** dteStart and dteEnd inside their data cards in
> Tree view. (Renaming is allowed even though the cards are locked.)

### 9c. Make Status read-only

A requester must not approve their own request, so the form shows Status
but does not let the user change it. New requests get the default value
Pending.

1.  In Tree view, select **Status_DataCard1** (the card itself, not the
    control inside it).

2.  In the Properties pane, select the **Advanced** tab. If properties
    show a padlock, select **Unlock to change properties**.

3.  Set the card's **DisplayMode** property to:

```text
DisplayMode.View
```

### 9d. Save and Cancel buttons

1.  Insert a **Button** below the form. Rename it *btnSave*, set
    **Text** to *"Save"* and **OnSelect** to:

```powerfx
If(
    IsBlank(dteStart.SelectedDate) || IsBlank(dteEnd.SelectedDate),
        Notify("Enter both a start date and an end date.", NotificationType.Error),
    dteEnd.SelectedDate < dteStart.SelectedDate,
        Notify("End date cannot be before start date.", NotificationType.Error),
    SubmitForm(frmLeave)
)
```

2.  Insert another **Button**. Rename it *btnCancel*, set **Text** to
    *"Cancel"* and **OnSelect** to:

```powerfx
ResetForm(frmLeave);
Back()
```

3.  Select **frmLeave** and set **OnSuccess**:

```powerfx
Notify("Leave request saved.", NotificationType.Success);
Navigate(scrRequests, ScreenTransition.Fade)
```

4.  Set **OnFailure**:

```powerfx
Notify("Could not save the request: " & frmLeave.Error, NotificationType.Error)
```

![scrRequestForm with frmLeave and the Cancel and Save buttons. Unwanted fields such as Status Reason and Record Created On should already be removed.](images/image12.png)

**Figure 12.** *scrRequestForm with frmLeave and the Cancel and Save
buttons. Unwanted fields such as Status Reason and Record Created On
should already be removed.*

![The form after adding buttons. Your form should show only the seven lab fields.](images/image13.png)

**Figure 13.** *The form after adding buttons. Your form should show
only the seven lab fields.*

> ⚠️ **WHY THIS MATTERS:** **SubmitForm** checks required fields, saves the record to Dataverse, then runs **OnSuccess** or **OnFailure**. **frmLeave.Error** contains the reason for a failure (for example a missing required value or a permission error).

> ✅ **CHECKPOINT:** Preview from **scrHome** (select scrHome, then **F5**):
>
> 1) **New Leave Request** → enter a request with End Date earlier than Start Date → **Save** shows the date error and nothing is saved.
>
> 2) Correct the dates → **Save** shows **Leave request saved.** and returns to the list, where the new request appears.
>
> 3) Select an existing request in the list → the form opens with its values → change the Reason → **Save** updates it.
>
> 4) The Total and Pending counts on scrHome have increased by one.

## Step 10: Variables and collections

**Time:** 10 minutes

### 10a. The variable you already used

**varSelectedRequest** is a *global variable*, created with **Set()**.
Global variables are available on every screen. You set it in
galRequests.OnSelect (the row the user picked) and cleared it with
**Blank()** for new requests; frmLeave.Item reads it.

1.  In the app authoring menu, select **Variables (x)**.

2.  Expand **Global variables** and select **varSelectedRequest**. In
    preview it holds the last selected request; in the editor it may be
    blank.

3.  Note in your lab notes: why is a variable needed here instead of
    referring to *galRequests.Selected* directly from the form? (Hint:
    the New buttons are on two different screens and must clear the
    selection.)

### 10b. Create a collection

1.  In Tree view, select **App** (at the top, above the screens).

2.  Choose **OnStart** in the property drop-down and enter:

```powerfx
ClearCollect(colLeaveTypes, \["Annual Leave", "Sick Leave", "Personal Leave", "Others"\])
```

3.  In Tree view, select **…** next to **App** → **Run OnStart**.

4.  Select **Variables (x)** → **Collections** → **colLeaveTypes** to
    see its four rows.

5.  On **scrHome**, insert a **Drop down** (Classic) and set its
    **Items** to *colLeaveTypes*. Preview it: the four leave types
    appear.

> 📝 **NOTE:** A collection is temporary data that exists only while the app is open. It is not saved and does not replace the Dataverse table. The form still uses the **Leave Type** choice column from Dataverse, which is the source of truth. Delete the demo drop-down once you have tested it if you do not need it.

> ✅ **CHECKPOINT:** **colLeaveTypes** appears under Collections with four rows. Select **Save** on the command bar.

# Part D — Connectors and other data sources

**Time:** 10 minutes

Dataverse is the required data source for this app. Use this part to
understand how other sources would be added. Do not replace the
Dataverse table with another source.

1.  In Studio, select **Data (cylinder)** in the app authoring menu.

2.  Find **Leave Requests** in the Data pane. Hover over it: it uses the
    **Microsoft Dataverse** connector. Write that in your lab notes.

3.  Select **Add data** and type *SharePoint* in the search box. Note
    that SharePoint, Excel Online, SQL Server and Office 365 Users
    appear as **connectors**. Close the pane without adding anything
    (unless the instructor gives you an approved practice SharePoint
    list).

4.  Answer in your lab notes:

    - Which connector does the Leave Requests table use?

    - Where in Studio would you add a second data source, such as an
      Office 365 Users connector to look up the signed-in user?

    - Why does sharing the app **not** automatically give a user access
      to the Leave Requests data? (Hint: Part F.)

# Part E — AI-assisted app building with natural language

**Time:** 15 minutes

Copilot features depend on your tenant, region and licence. If you do
not see them, write *"Copilot app creation not available in this
environment"* in your lab notes and continue with Part F.

1.  Open a new browser tab on **https://make.powerapps.com** (same
    environment).

2.  On the **Home** page, select **Start with data**, then **Create new
    data**. The table designer opens with a **Copilot** pane.

3.  Paste this prompt into the Copilot pane and send it. The prompt asks
    for a differently named table so it does not change your lab table:

```text
Create a table called AI Leave Request to track employee leave requests,
with columns Request Title, Employee Name, Leave Type (Annual Leave,
Sick Leave, Personal Leave, Others), Start Date, End Date, Reason, and
Status (Pending, Approved, Rejected; default Pending). Add 5 sample rows.
```

4.  Review the table Copilot proposes. Ask for changes in the Copilot
    pane if a column type is wrong (for example, "Make Start Date a date
    only column").

5.  Select **Save and exit**. Power Apps generates a canvas app
    connected to the new table and opens it in Studio.

6.  Inspect the generated app and record in your lab notes:

    - Which screens, galleries and forms were generated?

    - Are the column data types correct (dates as dates, Leave Type and
      Status as choices)?

    - Does it check that End Date is not before Start Date? (Usually
      not: generated apps rarely include business validation.)

    - What would you need to change before giving it to employees,
      including security?

7.  Close the generated app without publishing it. Your lab deliverable
    is the app you built in Part C.

> ⚠️ **IMPORTANT:** Never assume generated formulas, column types or security settings are correct. Test generated apps against the same checklist as a hand-built app (Part G).

# Part F — Responsive design and sharing

**Time:** 20 minutes

## F1. Make the layout responsive

1.  In Studio, select **Settings** (gear icon on the command bar, or
    **…** → **Settings**), then **Display**.

2.  Turn **Scale to fit** **Off**. **Lock aspect ratio** turns off
    automatically. Turn **Lock orientation** **Off**. Close Settings.

> **✓ You should see:** Every screen's Width becomes *Max(App.Width,
> App.DesignWidth)*, so screens now follow the window size.

3.  Make the main controls follow the screen width. Select each control
    and set these properties:

| **Control**  | **Property** | **Formula**                        |
|--------------|--------------|------------------------------------|
| galRequests  | Width        | Parent.Width - 40                  |
| galRequests  | Height       | Parent.Height - galRequests.Y - 80 |
| frmLeave     | Width        | Parent.Width - 40                  |
| lblHomeTitle | Width        | Parent.Width - 40                  |

4.  Set **X** to *20* for each of these controls, so they keep a
    20-pixel margin on both sides.

5.  Select **Preview (▷)**. Resize the browser window from full width to
    narrow and check that the gallery, form and buttons stay visible and
    readable. Press **Esc** when done.

> 📝 **NOTE:** For a fully responsive layout, use **Insert → Layout → Horizontal container** and **Vertical container**. Containers position their child controls automatically, so you do not set X and Y by hand. This is the recommended approach for production apps.

## F2. Save and publish

1.  Select **Save** on the command bar.

2.  Select **Publish** (icon to the right of Save), then **Publish this
    version**.

> **✓ You should see:** A confirmation that the app was published. Users
> only see a new version after you publish it.

## F3. Share the app with the right data access

1.  Go back to **https://make.powerapps.com → Apps**. Select **Employee
    Leave Management**, then **Share** on the command bar.

2.  In the **Share** pane, type the name of the approved test user and
    select them.

3.  Leave the permission as **User** (can use the app). Do not choose
    **Co-owner** for an end user.

4.  Because the app uses a Dataverse table, the pane offers security
    roles (**More security roles** or **Data permissions**). Select the
    role the instructor named for this lab (it must grant Read, Create
    and Write on Leave Request).

5.  Untick **Send an email invitation** unless the instructor asks you
    to send one, then select **Share**.

> ⚠️ **IMPORTANT:** Sharing the app and granting data access are two separate things. If the user has the app but no security role on the Leave Request table, the app opens but shows no data and cannot save. If you cannot assign security roles yourself, ask the instructor or environment administrator.

> ✅ **CHECKPOINT:** Sign in as the test user in a private browser window, open the app from **Apps**, and confirm the list loads and a new request can be saved.

# Part G — Test the app

**Time:** 15 minutes

Run each test in **Preview** (or the published app) and record **Pass**
or **Fail** with a screenshot or short note.

| **Test**           | **Action**                                | **Expected result**                                              | **Result** |
|--------------------|-------------------------------------------|------------------------------------------------------------------|------------|
| T1 Data source     | Open the Data pane                        | Leave Requests is listed under Dataverse                         |            |
| T2 Dashboard       | Open scrHome                              | Total, Pending and Approved counts match the table               |            |
| T3 Navigation      | Use every button: View, New, Home, Cancel | Each opens the correct screen; Cancel discards changes           |            |
| T4 Search          | Type an employee name, e.g. *Meera*       | Only that employee's requests are listed                         |            |
| T5 Status filter   | Select **Rejected**, then **All**         | Only rejected requests, then all requests                        |            |
| T6 Empty result    | Search for *zzz*                          | The No leave requests message appears                            |            |
| T7 Create          | Submit a valid new request                | Success message; request appears in the list with Status Pending |            |
| T8 Date validation | Set End Date before Start Date and Save   | Error message; nothing saved                                     |            |
| T9 Edit            | Select a request, change Reason, Save     | The change is saved and shown in the list                        |            |
| T10 Status locked  | Open any request                          | Status is shown but cannot be changed                            |            |
| T11 Collection     | Check Variables → Collections             | colLeaveTypes has four rows                                      |            |
| T12 Responsive     | Preview at full and narrow widths         | Controls remain visible and usable                               |            |
| T13 Sharing        | Open the app as the test user             | Data loads and a request can be saved                            |            |

## Lab notes checklist

- Environment and solution name

- Answers to Part A and Part D questions

- Choice of variable vs. Selected (Step 10a)

- Part E observations, or a note that Copilot was unavailable

- Test table T1–T13 with evidence

# Troubleshooting

| **Symptom**                            | **Likely cause**                                                        | **Fix**                                                                                                          |
|----------------------------------------|-------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| Cannot create a table                  | Wrong environment or missing permissions                                | Check the environment selector. Ask the instructor for access; do not change roles yourself.                     |
| Leave Requests not listed in Add data  | App and table are in different environments, or the table was not saved | Confirm the environment at the top right of Studio, publish the table, then select **Refresh** in the Data pane. |
| Red error on a choice comparison       | Typed the choice as text ("Pending")                                    | Delete it and pick the value from IntelliSense: 'Status (Leave Requests)'.Pending                                |
| Yellow triangle on CountIf or a filter | Delegation warning                                                      | Acceptable for small lab data. Note it for production.                                                           |
| Dates show 05:30 or shift by a day     | Date column time zone adjustment is User local                          | Recreate the column with **Date only** before loading data. Use Text(date, "dd mmm yyyy") in labels.             |
| Formula error on dteStart or frmLeave  | Control not renamed, or name typed differently                          | Check the exact names in Tree view against "Names used in this lab".                                             |
| Form shows "No item to display"        | Form is in Edit mode with no record (Item is blank)                     | Set frmLeave **DefaultMode** to *FormMode.New*, and open the form with NewForm() or EditForm().                  |
| Form does not save                     | Required field empty, wrong DataSource, or no table permission          | Read the OnFailure message; check required fields and the user's security role.                                  |
| App.OnStart collection is empty        | OnStart has not run since you edited it                                 | Tree view → App → **…** → **Run OnStart**.                                                                       |
| Shared user sees no data               | App shared, but no Dataverse security role                              | Assign a role with Leave Request privileges (Part F3).                                                           |

!["No item to display": the form has DefaultMode Edit and no record. Set DefaultMode to FormMode.New.](images/image14.png)

**Figure 14.** *"No item to display": the form has DefaultMode Edit and
no record. Set DefaultMode to FormMode.New.*
