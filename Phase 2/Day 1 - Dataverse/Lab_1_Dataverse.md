# Lab 1 — Dataverse

Supplier Issue Management: tables, relationships, validation, import and
security

Step-by-step lab guide · Estimated time 3 to 3.5 hours

**Companion workbook:** [Lab_1_Data.xlsx](Lab_1_Data.xlsx)

## Contents

| **Part**         | **What you do**                                                            | **Time** |
|------------------|----------------------------------------------------------------------------|----------|
| Before you start | Read the introduction, objectives, prerequisites and how to use this guide | 10 min   |
| 1                | Understand the business problem                                            | 10 min   |
| 2                | Prepare your environment and create the solution                           | 15 min   |
| 3                | Design the data model on paper                                             | 15 min   |
| 4                | Create the Supplier table                                                  | 15 min   |
| 5                | Create the Supplier Issue table                                            | 20 min   |
| 6                | Create the Corrective Action table                                         | 15 min   |
| 7                | Create alternate keys                                                      | 10 min   |
| 8                | Add business rules                                                         | 20 min   |
| 9                | Add a rollup column and a formula column                                   | 15 min   |
| 10               | Import and validate the sample data                                        | 35 min   |
| 11               | Configure and test security roles                                          | 30 min   |
| 12               | Test the solution and record evidence                                      | 20 min   |

## How to use this guide

- **Numbered steps** are actions. Do them in order. Text in **bold** is
  something you click or select on screen; text in *italics* is
  something you type exactly as written.

- **✓ You should see** lines tell you what the screen should look like
  after a step. If it does not, stop and fix it before moving on.

- **Checkpoint** boxes at the end of each part list what must be true
  before you start the next part.

- Screenshots were taken in the instructor's environment. Your schema
  prefix (for example *sup\_* or *silab\_*), environment name and
  business unit will be different. That is expected.

- Menu labels in Power Apps change from time to time. If a label differs
  slightly from this guide, choose the closest match and tell the
  instructor.

## Names used in this lab

Use these names exactly. Later steps, the workbook and the tests all
depend on them.

| **Item**                            | **Name to use**                                                                                |
|-------------------------------------|------------------------------------------------------------------------------------------------|
| Solution                            | Supplier Issue Management Lab                                                                  |
| Tables (display name / plural name) | Supplier / Suppliers; Supplier Issue / Supplier Issues; Corrective Action / Corrective Actions |
| Primary name columns                | Supplier Name; Issue Title; Action Reference                                                   |
| Status columns                      | Supplier Status (Supplier); Issue Status (Supplier Issue); Action Status (Corrective Action)   |
| Alternate keys                      | Supplier Reference Key; Supplier Name Key; Issue Reference Key; Action Reference Key           |
| Dataflows                           | Suppliers Import; Supplier Issues Import; Corrective Actions Import                            |
| Security roles                      | Issue Coordinator; Operations Manager; Read-only Auditor                                       |

# Introduction

Microsoft Dataverse is a governed data platform that provides a secure,
structured foundation for managing business data across Microsoft Power
Platform. It keeps data consistent, enforces business logic close to the
data, and controls who can see and change each record.

In this module you work with tables, columns, relationships and choices;
business rules; rollup and formula columns; alternate keys; and security
roles with row-level access. You also see how solutions support
application lifecycle management (ALM), and how Dataverse feeds Power
Apps, Power Automate and Copilot Studio agents.

The lab is built around one realistic scenario. You design the data
layer, prove that it enforces the important rules, load sample data, and
secure it by role.

## Learning objectives

By the end of this module, you will be able to:

1.  Explain the role of Dataverse as a governed data foundation for
    Microsoft Power Platform.

2.  Create and configure tables, columns, relationships, choices and
    alternate keys to model business data.

3.  Apply business rules, rollup columns and formula columns to enforce
    and surface business logic.

4.  Configure security roles and row-level access so that each role sees
    and changes only what it needs.

5.  Organise work in a solution to support application lifecycle
    management (ALM).

6.  Explain how Dataverse integrates with Power Apps, Power Automate and
    Copilot Studio agents.

7.  Model a business scenario in Dataverse using appropriate structures,
    relationships, validation and governance.

## Prerequisites

- Access to the training environment with a Dataverse database (the
  instructor gives you its name).

- A Microsoft work or school training account with the **Environment
  Maker** role in that environment. Parts 11 and 12 also need **System
  Administrator** or an instructor to create roles.

- Two or three approved **test user** accounts for the security tests in
  Part 11 (supplied by the instructor).

- The workbook **Lab_1_Data.xlsx**, saved to your computer.

Workbook link: [Lab1
Data.xlsx](https://docs.google.com/spreadsheets/d/1BSgiehd-BVa-rzz484RVPFozFXXChdwk/edit?usp=drive_link&ouid=102898179734746143826&rtpof=true&sd=true).
Download it as an .xlsx file (File → Download → Microsoft Excel).

> ⚠️ **IMPORTANT:** Work only in the training environment and use only the fictional data in the workbook. Do not enter real supplier, employee or customer data.

# Part 1 — Understand the business problem

**Time:** 10 minutes

## Scenario

A company works with many suppliers. Teams track supplier issues in
separate Excel files and email threads. The same supplier appears under
slightly different names; the same issue is logged twice; corrective
actions are buried in comments; and managers cannot tell who owns an
action or whether it is overdue.

The Operations Manager wants one structured, governed data source. The
first release must track suppliers, issues and corrective actions; make
important information mandatory; keep the links between records; and
give each role only the access it needs.

## Business requirements

Every requirement below is built in a later part and proved by a test in
Part 12.

| **\#** | **Requirement**                                                                                                 | **Built in** | **Tested by** |
|--------|-----------------------------------------------------------------------------------------------------------------|--------------|---------------|
| R1     | Each supplier has a unique supplier reference and a name.                                                       | Parts 4, 7   | T1, T7        |
| R2     | Each issue belongs to one supplier; a supplier can have many issues.                                            | Part 5       | T3            |
| R3     | Each issue has a reference, title, category, severity, status, date reported, owner and target resolution date. | Part 5       | T2            |
| R4     | An issue can have several corrective actions. Each action has an owner, due date, status and completion notes.  | Part 6       | T4            |
| R5     | An issue cannot be marked Closed unless closure evidence is recorded.                                           | Part 8       | T6            |
| R6     | The target resolution date cannot be earlier than the date reported.                                            | Part 8       | T5            |
| R7     | Managers can see how many actions are still open on each issue and how many days remain to its target date.     | Part 9       | T8            |
| R8     | Users have no more access than their job requires.                                                              | Part 11      | T9            |

## Your role

You are the Power Platform maker responsible for the data layer. You are
**not** building a complete app in this lab. You must make defensible
design choices and prove, with tests, that the data model enforces the
rules above.

# Part 2 — Prepare your environment

**Time:** 15 minutes

**Where to work:** open **https://make.powerapps.com** in your browser
and sign in with the training account supplied by the instructor.

## 2.1 Select the training environment

1.  At the top right of Power Apps, select the **Environment** selector
    (it shows the current environment name).

2.  In the **Select environment** panel, select the training environment
    named by the instructor.

![The Select environment panel. Choose the training environment, not your default environment.](images/image1.png)

**Figure 1.** *The Select environment panel. Choose the training
environment, not your default environment.*

> **✓ You should see:** The environment name at the top right changes to
> the training environment.

3.  In the left navigation, select **Tables**. If you see a list of
    tables, Dataverse is available.

4.  If there is no **Tables** option, or you see a message that the
    environment has no Dataverse database, **stop and tell the
    instructor**. Do not create a new environment and do not start a
    trial or buy a licence.

## 2.2 Create the solution

1.  In the left navigation, select **Solutions**. If you cannot see it,
    select **More** first.

2.  On the command bar, select **New solution**.

![The Solutions page. New solution is on the command bar.](images/image2.png)

**Figure 2.** *The Solutions page. New solution is on the command bar.*

3.  In the **New solution** panel, enter these values:

| **Field**    | **Value**                                                                                                      |
|--------------|----------------------------------------------------------------------------------------------------------------|
| Display name | *Supplier Issue Management Lab*                                                                                |
| Name         | *SupplierIssueManagementLab* (filled in automatically; no spaces)                                              |
| Publisher    | The training publisher named by the instructor. Do not use **Default Publisher** or **CDS Default Publisher**. |
| Version      | Leave as *1.0.0.0*                                                                                             |

4.  Select **Create**.

> **✓ You should see:** The new solution in the Solutions list with your
> publisher next to it.

5.  Select the solution's display name, **Supplier Issue Management
    Lab**, to open it.

![The new, empty solution. Every object you create in this lab is added here.](images/image3.png)

**Figure 3.** *The new, empty solution. Every object you create in this
lab is added here.*

> **✓ You should see:** The solution name at the top of the page and an
> **Objects** list showing **All (0)**.

6.  Write down the environment name, solution name and publisher prefix
    (for example *sup*) in your lab notes.

## 2.3 Working inside the solution

A **solution** is a container that records which components belong to
your project: tables, columns, keys, business rules, dataflows and
security roles. When the work is finished, you export the solution as
one .zip file and import it into another environment, for example from
Development to Test and later to Production. Only components that are
**inside** the solution travel with it.

Components built outside the solution are not lost. They land in the
environment's **Default Solution**, mixed in with every other maker's
work, and you must find them and add them to your solution by hand.
Building inside the solution from the start avoids that clean-up and
gives every component your publisher prefix.

Follow these rules for the rest of the lab:

1.  **Always start from Solutions → Supplier Issue Management Lab.** Do
    not start from **Tables** or **Dataflows** in the left navigation;
    components created there are not added to your solution.

2.  **Create new components from the solution's New menu:**

    - Tables: **New → Table → Table (advanced properties)**

    - Dataflows: **New → Automation → Dataflow**

3.  **Change an existing table from inside the solution.** Open the
    table from the solution's **Tables** list, then add columns, keys or
    business rules there. These belong to the table, so they travel with
    it.

4.  **Add components created elsewhere with Add existing.** Security
    roles are created in the Power Platform admin center (Part 11), so
    you add them afterwards.

5.  **Publish after each part.** Select **Publish all customizations**
    on the solution's command bar.

| **Component**                                                                         | **Part** | **How it gets into the solution**                                             |
|---------------------------------------------------------------------------------------|----------|-------------------------------------------------------------------------------|
| Supplier, Supplier Issue and Corrective Action tables                                 | 4–6      | **New → Table** inside the solution                                           |
| Columns, choices, lookups, alternate keys, business rules, rollup and formula columns | 4–9      | Created on a table opened from inside the solution                            |
| Supplier Issues Import and Corrective Actions Import dataflows                        | 10       | **New → Automation → Dataflow** inside the solution                           |
| Issue Coordinator, Operations Manager and Read-only Auditor roles                     | 11       | Created in the admin center, then **Add existing → Security → Security role** |

> 📝 **NOTE:** A solution carries **definitions**, not data. The 136 rows you import in Part 10 do not travel when the solution is exported. In a new environment you import the solution, then run the dataflows again to load the data.
>
> Do not use **Set preferred solution** as a shortcut in this lab. Dataflows do not support preferred solutions.

> ✅ **CHECKPOINT:** You are in the training environment, the solution **Supplier Issue Management Lab** exists and is open, and your publisher prefix is recorded.

# Part 3 — Design the data model before building

**Time:** 15 minutes

Agree the design on paper with your table group before you build
anything. Changing a column's data type or a date column's behaviour
after data is loaded is difficult or impossible, so decisions made here
save rework later.

## 3.1 Tables and columns

| **Table** | **Purpose** | **Columns (required columns in bold)** |
| --- | --- | --- |
| Supplier | One row per supplier | **Supplier Name** (primary name column)<br>**Supplier Reference** (text)<br>Supplier Status (choice)<br>Contact Email (email) |
| Supplier Issue | One row per reported issue | **Issue Title** (primary name column)<br>**Issue Reference** (text)<br>**Supplier** (lookup to Supplier)<br>Category, Severity, Issue Status (choices)<br>**Date Reported**, **Target Resolution Date** (date only)<br>Owner (built-in)<br>Closure Evidence (multiple lines of text) |
| Corrective Action | One action to resolve an issue or prevent it recurring | **Action Reference** (primary name column)<br>**Supplier Issue** (lookup to Supplier Issue)<br>**Action Description** (multiple lines of text)<br>**Due Date** (date only)<br>Action Status (choice)<br>Owner (built-in)<br>Completion Notes (multiple lines of text) |

## 3.2 Relationships

- **Supplier 1 → many Supplier Issues.** The *Supplier* lookup column
  lives on the **Supplier Issue** table (the "many" side).

- **Supplier Issue 1 → many Corrective Actions.** The *Supplier Issue*
  lookup column lives on the **Corrective Action** table.

- You never create these relationships separately. Creating the lookup
  column creates the relationship automatically.

## 3.3 Keys and uniqueness

Dataverse gives every row a hidden unique ID (a GUID). That is the
technical key. Supplier Reference, Issue Reference and Action Reference
are **business** identifiers that people read and type. A text column is
**not** unique just because you intend it to be: two users can both type
SUP-1001. In Part 7 you enforce uniqueness with **alternate keys**,
which also let the import connect issues to suppliers and actions to
issues.

## 3.4 Choice values

Create the choices exactly as listed. The workbook uses the same labels,
and the import rejects a value that differs by even one character or
space.

| **Table**         | **Choice column** | **Values, in this order**                               |
|-------------------|-------------------|---------------------------------------------------------|
| Supplier          | Supplier Status   | Active, Under Review, Inactive                          |
| Supplier Issue    | Category          | Quality, Delivery, Documentation, Compliance, Service   |
| Supplier Issue    | Severity          | Low, Medium, High, Critical                             |
| Supplier Issue    | Issue Status      | New, Investigating, Action Required, Monitoring, Closed |
| Corrective Action | Action Status     | Not Started, In Progress, Blocked, Completed            |

Use **local** choices (choices that belong to one column). Use a
**global** choice only when you deliberately want several tables to
share one value list. The two status columns stay separate because
issues and actions follow different lifecycles.

> ✅ **CHECKPOINT:** Your group agrees the three tables, the two relationships, the four alternate keys and the choice values above.

# Part 4 — Create the Supplier table

**Time:** 15 minutes

## 4.1 Create the table

1.  Open **Solutions → Supplier Issue Management Lab**.

2.  On the command bar, select **New → Table → Table (advanced
    properties)**.

![New → Table → Table (advanced properties), opened from inside the solution.](images/image4.png)

**Figure 4.** *New → Table → Table (advanced properties), opened from
inside the solution.*

3.  On the **Properties** tab of the **New table** panel, enter:

| **Field**                           | **Value**        |
|-------------------------------------|------------------|
| Display name                        | *Supplier*       |
| Plural name                         | *Suppliers*      |
| Advanced options → Type             | **Standard**     |
| Advanced options → Record ownership | **User or team** |

![The Properties tab. Enter the display and plural names, then expand Advanced options.](images/image5.png)

**Figure 5.** *The Properties tab. Enter the display and plural names,
then expand Advanced options.*

4.  Select the **Primary column** tab. Change **Display name** to
    *Supplier Name*. Set **Required** to **Business required**.

![The Primary column tab with Display name set to Supplier Name.](images/image6.png)

**Figure 6.** *The Primary column tab with Display name set to Supplier
Name.*

5.  Select **Save**. Wait until the table finishes creating (this can
    take a minute).

> **✓ You should see: Supplier** in the solution's **Tables** list, with
> its **Columns** page open.

> ⚠️ **IMPORTANT:** Check the plural name before you save. If the display name is accidentally *Suppliers*, you end up with a table called "Suppliers" and a plural of "Supplierss". Display names can be changed later, but the schema name (for example *sup_supplier*) cannot.

## 4.2 Add the columns

For each column below: on the table's **Columns** page select **New
column**, fill in the fields, then select **Save**.

1.  Add **Supplier Reference**:

| **Field**                                  | **Value**               |
|--------------------------------------------|-------------------------|
| Display name                               | *Supplier Reference*    |
| Data type                                  | **Single line of text** |
| Format                                     | **Text**                |
| Required                                   | **Business required**   |
| Advanced options → Maximum character count | *20*                    |

![Supplier Reference: Single line of text, Business required.](images/image7.png)

**Figure 7.** *Supplier Reference: Single line of text, Business
required.*

2.  Add **Supplier Status**:

| **Field**                | **Value**                                                                      |
|--------------------------|--------------------------------------------------------------------------------|
| Display name             | *Supplier Status*                                                              |
| Data type                | **Choice → Choice** (not Single line of text)                                  |
| Sync with global choice? | **No** (local choice)                                                          |
| Choices                  | *Active*, *Under Review*, *Inactive*. Select **New choice** to add each label. |
| Default choice           | **Active**                                                                     |
| Required                 | **Optional**                                                                   |

3.  Add **Contact Email**:

| **Field**    | **Value**                                          |
|--------------|----------------------------------------------------|
| Display name | *Contact Email*                                    |
| Data type    | **Single line of text**                            |
| Format       | **Email**                                          |
| Required     | **Optional** (not every supplier contact is known) |

![Contact Email: Single line of text with Format set to Email, Optional.](images/image8.png)

**Figure 8.** *Contact Email: Single line of text with Format set to
Email, Optional.*

4.  On the solution command bar, select **Publish all customizations**.

> 📝 **NOTE:** A text column that merely contains email addresses is not the same as an **Email** format column. The Email format validates the address and makes it clickable in apps.

> ✅ **CHECKPOINT:** The Supplier table has **Supplier Name** (primary, required), **Supplier Reference** (text, Business required), **Supplier Status** (Choice with three values) and **Contact Email** (Email format, Optional). Open each column and confirm its data type before continuing.

# Part 5 — Create the Supplier Issue table

**Time:** 20 minutes

## 5.1 Create the table

1.  In the solution, select **New → Table → Table (advanced
    properties)**.

2.  On the **Properties** tab, enter:

| **Field**                           | **Value**                                                               |
|-------------------------------------|-------------------------------------------------------------------------|
| Display name                        | *Supplier Issue*                                                        |
| Plural name                         | *Supplier Issues*                                                       |
| Advanced options → Type             | **Standard**                                                            |
| Advanced options → Record ownership | **User or team** (required for the row-level security tests in Part 11) |

![New table panel for Supplier Issue.](images/image9.png)

**Figure 9.** *New table panel for Supplier Issue.*

3.  Select the **Primary column** tab and change **Display name** to
    *Issue Title*. Leave the data type as single line of text. Set
    **Required** to **Business required**.

4.  Select **Save** and wait for the table to finish creating.

## 5.2 Add the columns

Select **New column** for each row below. Every setting not listed can
stay at its default. For Choice columns, select No under Sync with
global choice?, type each value in Other settings into a Label box
(select + New choice to add the next one), and leave the generated Value
numbers as they are.

| **Display name**       | **Data type and format**             | **Required**      | **Other settings**                                                               |
|------------------------|--------------------------------------|-------------------|----------------------------------------------------------------------------------|
| Issue Reference        | Single line of text → Text           | Business required | Max 20 characters                                                                |
| Supplier               | Lookup                               | Business required | Related table: **Supplier**                                                      |
| Category               | Choice → Sync with global choice: No | Optional          | Quality, Delivery, Documentation, Compliance, Service                            |
| Severity               | Choice → Sync with global choice: No | Optional          | Low, Medium, High, Critical                                                      |
| Issue Status           | Choice → Sync with global choice: No | Optional          | New, Investigating, Action Required, Monitoring, Closed. Default choice: **New** |
| Date Reported          | Date and time → **Date only**        | Business required | Advanced options → Time zone adjustment: **Date only**                           |
| Target Resolution Date | Date and time → **Date only**        | Business required | Advanced options → Time zone adjustment: **Date only**                           |
| Closure Evidence       | Multiple lines of text → Text        | Optional          | Part 8 makes it mandatory only when an issue is Closed                           |

> 📝 **NOTE:** **Owner** is not in this list on purpose. Because the table is user-or-team owned, Dataverse already added a built-in **Owner** column. Use it; do not add your own owner text column.
>
> Set Time zone adjustment (previously called Behavior) on each date column before saving. Once a date column has data, you cannot change it back.

1.  After adding all eight columns, select **Publish all
    customizations**.

2.  Open the table's **Columns** page and type *sup* (or your prefix) in
    the search box to list only your columns.

![Supplier Issue columns after Part 5. Check data type and Required for every row.](images/image10.png)

**Figure 10.** *Supplier Issue columns after Part 5. Check data type and
Required for every row.*

> **✓ You should see:** The eight columns above plus **Issue Title**
> marked *Primary name column*. **Required** shows *Yes* for Issue
> Reference, Supplier, Date Reported, Target Resolution Date and Issue
> Title.

> ✅ **CHECKPOINT:** Open **Supplier Issue → Relationships**. You should see a **many-to-one** relationship to **Supplier**. If it is missing, the Supplier lookup was not saved.

# Part 6 — Create the Corrective Action table

**Time:** 15 minutes

## 6.1 Create the table

1.  In the solution, select **New → Table → Table (advanced
    properties)**.

![New → Table → Table (advanced properties).](images/image11.png)

**Figure 11.** *New → Table → Table (advanced properties).*

2.  On the **Properties** tab, enter:

| **Field**                           | **Value**            |
|-------------------------------------|----------------------|
| Display name                        | *Corrective Action*  |
| Plural name                         | *Corrective Actions* |
| Advanced options → Type             | **Standard**         |
| Advanced options → Record ownership | **User or team**     |

![New table panel for Corrective Action, with Type set to Standard.](images/image12.png)

**Figure 12.** *New table panel for Corrective Action, with Type set to
Standard.*

3.  Select the **Primary column** tab and change **Display name** to
    *Action Reference*. Set **Required** to **Business required**.

![Primary column renamed to Action Reference.](images/image13.png)

**Figure 13.** *Primary column renamed to Action Reference.*

4.  Select **Save**, wait for the table to be created, then open
    **Columns**.

5.  Select the **Action Reference** column, set **Required** to
    **Business required**, and select **Save**. (The primary column is
    Optional by default, and the import relies on every action having a
    reference.)

## 6.2 Add the columns

| **Display name**   | **Data type and format**             | **Required**      | **Other settings**                                                            |
|--------------------|--------------------------------------|-------------------|-------------------------------------------------------------------------------|
| Supplier Issue     | Lookup                               | Business required | Related table: **Supplier Issue**                                             |
| Action Description | Multiple lines of text → Text        | Business required | —                                                                             |
| Due Date           | Date and time → **Date only**        | Business required | Advanced options → Time zone adjustment: Date only                            |
| Action Status      | Choice → Sync with global choice: No | Optional          | Not Started, In Progress, Blocked, Completed. Default choice: **Not Started** |
| Completion Notes   | Multiple lines of text → Text        | Optional          | —                                                                             |

1.  After adding all five columns, select **Publish all
    customizations**.

![Corrective Action columns. In this screenshot Action Reference still shows Required = No; yours should show Yes after step 6 above.](images/image14.png)

**Figure 14.** *Corrective Action columns. In this screenshot Action
Reference still shows Required = No; yours should show Yes after step 6
above.*

> **✓ You should see:** Action Reference, Supplier Issue, Action
> Description and Due Date show **Required = Yes**.

> ✅ **CHECKPOINT:** Open **Supplier Issue → Relationships**. You should now see **two** relationships: many-to-one to **Supplier**, and one-to-many to **Corrective Action**. If the second is missing, the Supplier Issue lookup was created on the wrong table.

# Part 7 — Create alternate keys

**Time:** 10 minutes

> ⚠️ **WHY THIS MATTERS:** An alternate key makes a column unique (Dataverse blocks a second SUP-1001), and it lets an import find an existing row by a business value instead of the hidden GUID. Part 10 uses these keys to link issues to suppliers and actions to issues, and to update rows instead of duplicating them when an import is run twice.

Create the four keys below. For each one: open the table from inside the
solution, select **Keys**, then **New key**.

| **Table**         | **Key display name**   | **Column to tick** | **Used for**                                                                                               |
|-------------------|------------------------|--------------------|------------------------------------------------------------------------------------------------------------|
| Supplier          | Supplier Reference Key | Supplier Reference | Blocks duplicate references (test T7); upserts on re-import                                                |
| Supplier          | Supplier Name Key      | Supplier Name      | Links Supplier Issues to suppliers during import (the workbook's Supplier column holds supplier **names**) |
| Supplier Issue    | Issue Reference Key    | Issue Reference    | Links Corrective Actions to issues during import; upserts                                                  |
| Corrective Action | Action Reference Key   | Action Reference   | Upserts on re-import                                                                                       |

1.  Open **Supplier → Keys** and select **New key**.

2.  Enter the **Display name**, tick **only** the column listed in the
    table, and select **Save**.

![The Key panel for Corrective Action, with only Action Reference ticked.](images/image15.png)

**Figure 15.** *The Key panel for Corrective Action, with only Action
Reference ticked.*

3.  Repeat for the other three keys.

4.  Return to each table's **Keys** page and select **Refresh** until
    every key's status shows **Active**. Building a key can take a few
    minutes.

> ⚠️ **IMPORTANT:** Do not start Part 10 until all four keys show **Active**. A key that is still **Pending** or shows **Failed** cannot be used in a dataflow mapping. If a key fails, the column usually already contains duplicate values: remove the duplicates, delete the key and create it again.

> ✅ **CHECKPOINT:** Four alternate keys exist and all show **Active**.

# Part 8 — Add business rules

**Time:** 20 minutes

A business rule applies logic without code. Its **Scope** decides where
it runs:

- **Entity** (shown as **Table** in some versions): runs on the server,
  so it applies to forms, imports, flows and other apps. Use this for
  data-quality rules.

- A specific form or **All forms**: runs only in model-driven app forms.
  Imports and flows bypass it.

Both rules in this part use **Entity** scope.

## 8.1 Rule A — Closure requires evidence (R5)

1.  In the solution, open **Supplier Issue**. Under **Customizations**,
    select **Business rules**.

![The Supplier Issue table page. Business rules is under Customizations.](images/image16.png)

**Figure 16.** *The Supplier Issue table page. Business rules is under
Customizations.*

2.  Select **New business rule**. The designer opens in a new browser
    tab.

3.  At the top of the designer, expand the rule header and set the name
    to *Closure Requires Evidence*. At the top right, set **Scope** to
    **Entity**.

4.  Select the **Condition** box on the canvas. In the **Properties**
    pane on the right, set **Display Name** to *Closed without
    evidence*.

5.  Configure the first rule line, then select **Apply**:

| **Setting** | **Value**            |
|-------------|----------------------|
| Source      | Entity               |
| Field       | **Issue Status**     |
| Operator    | **Equals**           |
| Type        | **Value**            |
| Value       | Tick **Closed** only |

![First rule line: Issue Status Equals Closed.](images/image17.png)

**Figure 17.** *First rule line: Issue Status Equals Closed.*

6.  Select **+ New** under **Rules** to add a second line:

| **Setting** | **Value**                 |
|-------------|---------------------------|
| Source      | Entity                    |
| Field       | **Closure Evidence**      |
| Operator    | **Does not contain data** |

7.  Set **Rule Logic** to **AND** and select **Apply**.

![Both rule lines joined with AND. The text view confirms the expression.](images/image18.png)

**Figure 18.** *Both rule lines joined with AND. The text view confirms
the expression.*

> **✓ You should see:** Condition Expression: (Issue Status Equals
> \[Closed\]) AND (Closure Evidence Does not contain data).

8.  Select the **Components** tab, drag **Show Error Message** onto the
    **check mark (✓)** to the right of the condition (the *true*
    branch).

9.  In the error message's **Properties**, set **Field** to **Closure
    Evidence** and **Message** to *Add closure evidence before closing
    this issue.* Select **Apply**.

![Show Error Message on the true branch, attached to Closure Evidence.](images/image19.png)

**Figure 19.** *Show Error Message on the true branch, attached to
Closure Evidence.*

10. On the command bar, select **Validate**, then **Save**, then
    **Activate** and confirm.

> **✓ You should see:** The rule status changes to **Activated**. Close
> the designer tab and select **Refresh** on the Business rules list.

## 8.2 Rule B — Target date cannot precede report date (R6)

1.  On **Supplier Issue → Business rules**, select **New business
    rule**. Name it *Target Date After Report Date*, Scope **Entity**.

2.  Select the **Condition** and configure one rule line, then select
    **Apply**:

| **Setting**             | **Value**                  |
|-------------------------|----------------------------|
| Source                  | Entity                     |
| Field                   | **Target Resolution Date** |
| Operator                | **Is less than**           |
| Type                    | **Field**                  |
| Field (to compare with) | **Date Reported**          |

3.  Drag **Show Error Message** onto the condition's check mark. Field:
    **Target Resolution Date**. Message: *Target Resolution Date cannot
    be earlier than Date Reported.* Select **Apply**.

4.  **Validate**, **Save**, **Activate**.

> 📝 **NOTE:** If your designer does not offer **Type = Field** for this comparison, do not try to work around it on the form. Record the gap in your lab notes as "date rule needs server-side enforcement before production" and continue. Test T5 then records the gap instead of a block.

## 8.3 Required columns (R1, R3, R4)

Business required is set on the columns themselves (Parts 4–6). Confirm
this list now. If any column shows **Required = No** (primary name
columns such as Supplier Name often do), open the column, set
**Required** to **Business required**, select **Save**, then select
**Publish all customizations**:

| **Table**         | **Columns that must show Required = Yes**                                     |
|-------------------|-------------------------------------------------------------------------------|
| Supplier          | Supplier Name, Supplier Reference                                             |
| Supplier Issue    | Issue Title, Issue Reference, Supplier, Date Reported, Target Resolution Date |
| Corrective Action | Action Reference, Supplier Issue, Action Description, Due Date                |

> 📝 **NOTE:** **Business required** is enforced in apps and forms, not on every API or import path. That is why Rules A and B use Entity scope, and why Part 10 validates the source data.

> ✅ **CHECKPOINT:** **Supplier Issue → Business rules** lists two rules, both **Activated**, both with Scope **Entity**.

# Part 9 — Add a rollup column and a formula column

**Time:** 15 minutes

Managers want two numbers on every issue without anyone typing them
(R7): how many corrective actions are still open, and how many days
remain until the target date.

## 9.1 Open Actions (rollup column)

1.  In the solution, open **Supplier Issue → Columns** and select **New
    column**.

2.  Display name *Open Actions*. Data type **Number → Whole number**.
    Under **Behavior**, select **Rollup**. Select **Save**. The rollup
    editor opens in a new tab. (If it does not, select the Open Actions
    column and choose **Open rollup**.)

3.  In **Related entity**, select **Corrective Actions (Supplier
    Issue)**.

4.  Under **Filters**, add a condition: **Action Status** · **Does not
    equal** · **Completed**.

5.  Under **Aggregation**, select **Count** of **Corrective Action**.

6.  Select **Save and close**, then **Publish all customizations**.

> 📝 **NOTE:** Rollup columns are recalculated by a background job, roughly every hour, not instantly. To see a value immediately, open an issue and select the **refresh icon** next to Open Actions.

## 9.2 Days to Target (formula column)

1.  Select **New column** on Supplier Issue. Display name *Days to
    Target*. Data type **Formula**.

2.  In the formula box, type: DateDiff(UTCToday(), 'Target Resolution
    Date', TimeUnit.Days)

3.  Select **Save**, then **Publish all customizations**.

> **✓ You should see:** A positive number means days remaining; 0 means
> due today; a negative number means the target date has passed.

**Discussion:** Days to Target is only meaningful while an issue is
open. How would you show "overdue" only for issues that are not Closed:
in a view filter, in the app, or in another column? Write one sentence
in your lab notes.

> ✅ **CHECKPOINT:** Supplier Issue now has **Open Actions** (Rollup) and **Days to Target** (Formula) columns. They will show values after the import in Part 10.

# Part 10 — Import and validate the sample data

**Time:** 35 minutes

| **Item**            | **Detail**                                                                                                                                                                                                  |
|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Workbook            | Lab_1_Data.xlsx (sheets: Suppliers, Supplier Issues, Corrective Actions, Read Me)                                                                                                                            |
| Volumes             | 36 suppliers, 40 supplier issues, 60 corrective actions. All fictional.                                                                                                                                     |
| Import order        | **Suppliers → Supplier Issues → Corrective Actions.** A child row cannot link to a parent that does not exist yet.                                                                                          |
| How lookups resolve | Supplier Issues › *Supplier* holds supplier **names** → resolved through **Supplier Name Key**. Corrective Actions › *Supplier Issue* holds **ISS-** references → resolved through **Issue Reference Key**. |

## 10.1 Before you begin

1.  Confirm all four alternate keys show **Active** (Part 7) and both
    business rules are **Activated** (Part 8).

2.  Open the workbook and read the **Read Me** sheet.

![The Read Me sheet in Lab_1_Data.xlsx.](images/image20.png)

**Figure 20.** *The Read Me sheet in Lab_1_Data.xlsx.*

3.  Do **not** rename sheets or column headers. Where a header differs
    from a Dataverse column name, you fix it in the mapping, not in
    Excel. These are the only differences:

| **Workbook column**         | **Maps to Dataverse column** |
|-----------------------------|------------------------------|
| Supplier Issues › Title     | Issue Title                  |
| Supplier Issues › Status    | Issue Status                 |
| Corrective Actions › Status | Action Status                |

4.  Leave the **Owner** columns blank. They are intentionally empty:
    Owner must point to a real Dataverse user or team, not a label. You
    assign owners in 10.5.

> ⚠️ **WHY THIS MATTERS:** The data already satisfies Rules A and B: every Closed issue has closure evidence and no target date is earlier than its report date. If a row is rejected, the cause is a mapping or configuration problem, not bad data.

## 10.2 Import Suppliers

1.  In the solution, open the **Supplier** table. On the command bar,
    select **Import → Import data from Excel** (labels vary; choose the
    Excel import option).

2.  Upload **Lab_1_Data.xlsx** and select the **Suppliers** sheet.

3.  On the **Column mapping** step, set **Primary key** to **Supplier
    Reference Key**. This makes the import update existing rows instead
    of creating duplicates if you run it again.

4.  Check that the four columns are mapped: Supplier Name, Supplier
    Reference, Supplier Status, Contact Email. If a column shows
    **Unmapped** (for example supplier_suppliername), choose the
    matching source column from its dropdown. If Supplier Status shows
    **Possible match**, select **Accept match**: the warning appears
    only because the Excel column is text and the Dataverse column is a
    Choice. **Import** stays greyed out until every column shows
    **Mapped**.

![Column mapping for Suppliers. All four source columns show Mapped. Set Primary key to Supplier Reference Key (this screenshot still shows None).](images/image21.png)

**Figure 21.** *Column mapping for Suppliers. All four source columns
show Mapped. Set Primary key to Supplier Reference Key (this screenshot
still shows None).*

5.  Select **Import** and wait for it to finish.

6.  Open the **Supplier** table's data view.

![Imported suppliers in the table view.](images/image22.png)

**Figure 22.** *Imported suppliers in the table view.*

> **✓ You should see:** 36 rows. Reference values run from SUP-1001 to
> SUP-1036 and Supplier Status shows only Active, Under Review or
> Inactive.

## 10.3 Import Supplier Issues and resolve the Supplier lookup

1.  Go back to **Solutions → Supplier Issue Management Lab**. In the
    left pane, select **Objects**, then on the command bar select **New
    → Automation → Dataflow**.

2.  Name it *Supplier Issues Import*. Leave **Analytical entities only**
    unticked. Select **Create**.

![New dataflow panel.](images/image23.png)

**Figure 23.** *New dataflow panel.*

3.  Choose **Excel workbook**, upload **Lab_1_Data.xlsx**, and select
    **Next**. Tick only the **Supplier Issues** sheet and select
    **Transform data**. If **Next** is greyed out after the upload, you
    are not signed in yet: change **Connection name** to something short
    such as Lab1 Data (the long default only causes a warning), keep
    **Authentication kind** as **Organizational account**, select **Sign
    in**, then select **Next**. If no sign-in window appears, allow
    pop-ups for make.powerapps.com.

![Choose data: tick Supplier Issues only.](images/image24.png)

**Figure 24.** *Choose data: tick Supplier Issues only.*

4.  In Power Query, set the data types: select the **Date Reported**
    column header, then **Transform → Data type → Date**. If asked,
    choose **Replace current**. Repeat for **Target Resolution Date**.

![Changing column type. Choose Replace current.](images/image25.png)

**Figure 25.** *Changing column type. Choose Replace current.*

5.  Select **Next**. Under **Load settings**, choose **Load to existing
    table** and select the **Supplier Issue** table. The list shows
    schema names, so choose **supplier_SupplierIssue**.

6.  Set **Primary key** to **Issue Reference Key**. Leave **Delete rows
    that no longer exist in the query output** unticked.

![Destination settings. Load to existing table; set the Primary key (it is still empty in this screenshot).](images/image26.png)

**Figure 26.** *Destination settings. Load to existing table; set the
Primary key (it is still empty in this screenshot).*

7.  Map the columns (select **Auto map** first, then correct any that
    differ): The Supplier lookup appears as two destination rows, one
    for each Supplier key. Map Supplier to the row ending in
    **supplier_SupplierName** and leave the row ending in
    supplier_SupplierReference unmapped. Owner does not appear on this
    screen; you assign owners in 10.5.

| **Source column**                      | **Destination column**                                                     |
|----------------------------------------|----------------------------------------------------------------------------|
| Issue Reference                        | Issue Reference                                                            |
| Title                                  | Issue Title                                                                |
| Supplier                               | **Supplier.Supplier Name** (the lookup resolved through Supplier Name Key) |
| Category / Severity                    | Category / Severity                                                        |
| Status                                 | Issue Status                                                               |
| Date Reported / Target Resolution Date | Date Reported / Target Resolution Date                                     |
| Closure Evidence                       | Closure Evidence                                                           |
| Owner                                  | **Leave unmapped**                                                         |

![Completed mapping. Note Supplier → Supplier.SupplierName: the text is used only to find the existing Supplier row.](images/image27.png)

**Figure 27.** *Completed mapping. Note Supplier →
Supplier.SupplierName: the text is used only to find the existing
Supplier row.*

8.  Select **Publish**. The dataflow publishes and refreshes once.

9.  Open **Dataflows**, select the **…** next to *Supplier Issues
    Import*, then **Show refresh history**. Open the latest run. If any
    rows failed, select the table link under **Details** to open the
    error log. A message such as "The value Compliance is not a valid
    value" means a choice label does not exactly match the workbook (for
    example Compilance instead of Compliance). Correct the label, select
    **Save**, select **Publish all customizations**, then refresh the
    dataflow. The **Primary key** stops rows that already loaded from
    being duplicated.

> **✓ You should see:** Status **Succeeded** and 40 rows written to
> Supplier Issue, 0 failed.

> ⚠️ **IMPORTANT:** Refresh each dataflow **once**. If you refreshed without setting a Primary key, every refresh created another copy of all 40 rows. Delete the duplicates, set the key, and refresh again.

## 10.4 Import Corrective Actions and resolve the Supplier Issue lookup

1.  In the solution, select **Objects** in the left pane, then select
    New **→ Automation → Dataflow**. Name it *Corrective Actions Import*
    and select **Create**.

![New dataflow panel for Corrective Actions Import.](images/image28.png)

**Figure 28.** *New dataflow panel for Corrective Actions Import.*

2.  Choose **Excel workbook**, upload the file, tick only **Corrective
    Actions**, and select **Transform data**. If **Next** is greyed out,
    select **Sign in** first (see 10.3 step 3).

3.  Set **Due Date** to type **Date** (Replace current).

![Power Query preview of Corrective Actions: 7 columns, 60 rows.](images/image29.png)

**Figure 29.** *Power Query preview of Corrective Actions: 7 columns, 60
rows.*

4.  Select **Next**. Choose **Load to existing table** → **Corrective
    Action**. Set **Primary key** to **Action Reference Key**. In the
    list, choose **supplier_CorrectiveAction**. If **Primary key** is
    greyed out, check that **Tables → Corrective Action → Keys** shows
    Action Reference Key as **Active**. Then select the arrow next to
    **Publish → Save draft**, refresh the browser, reopen the dataflow
    with **… → Edit** and return to this page.

![Destination settings for Corrective Action.](images/image30.png)

**Figure 30.** *Destination settings for Corrective Action.*

5.  Map the columns. Check every row after **Auto map**: it can put
    Action Description on **supplier_ActionReference**, and it leaves
    **supplier_ActionStatus** unmapped because the workbook header is
    Status. For the Supplier Issue lookup, use the row ending in
    IssueReference:

| **Source column**  | **Destination column**                                                    |
|--------------------|---------------------------------------------------------------------------|
| Action Reference   | Action Reference                                                          |
| Supplier Issue     | **Supplier Issue.Issue Reference** (resolved through Issue Reference Key) |
| Action Description | Action Description                                                        |
| Due Date           | Due Date                                                                  |
| Status             | Action Status                                                             |
| Completion Notes   | Completion Notes                                                          |
| Owner              | **Leave unmapped**                                                        |

![Completed mapping. Supplier Issue resolves to the existing issue through its Issue Reference.](images/image31.png)

**Figure 31.** *Completed mapping. Supplier Issue resolves to the
existing issue through its Issue Reference.*

6.  Select **Publish**, wait for the refresh, and check the refresh
    history.

![Imported corrective actions.](images/image32.png)

**Figure 32.** *Imported corrective actions.*

> **✓ You should see:** 60 rows written, 0 failed.

## 10.5 Assign owners

1.  Open a few imported Supplier Issue rows (for example ISS-2001 to
    ISS-2005). In the solution, select **Objects → Tables → Supplier
    Issue**, then select **Edit** (or **Data**) to open the rows in a
    grid. If **Issue Reference** isn't shown, add it with **+ columns**,
    then sort it **A to Z** or use **Search**.

2.  Set **Owner** to an approved test user or a training team supplied
    by the instructor, and save. You can change **Owner** directly in
    the grid, or tick the row, select **Edit row using form**, then
    **Save & close**.

![Supplier Issue rows with Owner assigned to a team.](images/image33.png)

**Figure 33.** *Supplier Issue rows with Owner assigned to a team.*

3.  If the exercise does not require owner assignment, leave rows owned
    by your account and note that in your lab notes.

## 10.6 Validate the imported data

| **Check**              | **How**                                                                      | **Expected result**                                                            |
|------------------------|------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| Supplier rows          | Supplier table, row count                                                    | 36 rows; status values only Active, Under Review, Inactive                     |
| Supplier Issue rows    | Supplier Issue table                                                         | 40 rows; every row has a Supplier. Spot-check: ISS-2001 → Northstar Components |
| Corrective Action rows | Corrective Action table                                                      | 60 rows; every row has a Supplier Issue. Spot-check: ACT-3001 → ISS-2001       |
| Relationships          | Open supplier **Northstar Components**, then the related Supplier Issues tab | ISS-2001 and ISS-2006 are listed                                               |
| Rollup                 | Open ISS-2001, refresh Open Actions                                          | 3 (ACT-3001, ACT-3014 and ACT-3052 are not Completed)                          |
| Closure evidence       | Filter Supplier Issue by Issue Status = Closed                               | 8 rows, all with Closure Evidence                                              |
| No duplicates          | Refresh *Supplier Issues Import* a second time                               | Still 40 rows (the key updated them)                                           |

## Troubleshooting

| **Symptom**                       | **Likely cause**                                              | **Fix**                                                                        |
|-----------------------------------|---------------------------------------------------------------|--------------------------------------------------------------------------------|
| Choice value rejected             | Excel label differs from the Dataverse label                  | Compare character by character; check spaces and capital letters               |
| Lookup column blank, or row fails | Parent not imported yet, or the parent's key is not Active    | Import parents first; check Keys show Active; remap the lookup through the key |
| Rows doubled after refresh        | No Primary key selected in the dataflow                       | Delete duplicates, set the key, refresh once                                   |
| Business rule error during import | Status mapped wrongly, or Closure Evidence or a date unmapped | Read the error; it names the rule. Fix the mapping                             |
| Owner error                       | Owner column mapped to text                                   | Unmap Owner; assign real users or teams after import                           |
| Dataflow not in the solution      | Created from the Dataflows page                               | Solution → **Add existing → Automation → Dataflow**                            |

> ✅ **CHECKPOINT:** 36 / 40 / 60 rows loaded (or every rejected row documented and corrected); every issue links to its supplier and every action to its issue; re-running a dataflow creates no duplicates; both dataflows appear in the solution's Objects list.

# Part 11 — Configure and test security roles

**Time:** 30 minutes

Security administration may be limited to the instructor. If you cannot
create roles, complete the design in 11.1 and ask the instructor to
build and validate it.

## 11.1 Access design (least privilege)

| **Role** | **Supplier** | **Supplier Issue** | **Corrective Action** |
| --- | --- | --- | --- |
| Issue Coordinator | Read: Organization<br>Append To: Organization | Create, Read, Write, Append, Append To: Business Unit | Create, Read, Write, Append: Business Unit |
| Operations Manager | Read: Organization | Read: Organization<br>Write: Business Unit | Read: Organization<br>Write: Business Unit |
| Read-only Auditor | Read: Organization | Read: Organization | Read: Organization |

- **Delete, Assign** and **Share** are **None** for every role in this
  lab.

- **Append** lets a row point to another row; **Append To** lets other
  rows point to it. A coordinator's issue *appends to* a supplier, and
  an action *appends to* an issue.

- **Business Unit** scope: the user can act on rows owned by anyone in
  their business unit. **Organization**: all rows in the environment.

## 11.2 Create the Issue Coordinator role

1.  Open **https://admin.powerplatform.microsoft.com**. Select **Manage
    → Environments**, then the training environment.

2.  Select **Settings**. Under **Users + permissions**, select
    **Security roles**.

![Environment Settings. Security roles is under Users + permissions.](images/image34.png)

**Figure 34.** *Environment Settings. Security roles is under Users +
permissions.*

3.  Select **+ New role** and enter:

| **Field**                        | **Value**                                                                        |
|----------------------------------|----------------------------------------------------------------------------------|
| Role Name                        | *Issue Coordinator*                                                              |
| Business unit                    | The root business unit (the default)                                             |
| Description                      | *Creates and updates supplier issues and corrective actions*                     |
| Applies To                       | *Supplier Issue Lab*                                                             |
| Summary of Core Table Privileges | *Create, read and write issues and actions in own business unit; read suppliers* |
| Member's privilege inheritance   | Leave the default                                                                |

![Create New Role panel. All starred fields are required.](images/image35.png)

**Figure 35.** *Create New Role panel. All starred fields are required.*

4.  Select **Save**. The role's privilege page opens on the **Tables**
    tab.

5.  Change the filter from **Show only assigned tables** to **Show all
    tables**. Type *Supplier issue* in the search box.

6.  Set the **Supplier Issue** row as in 11.1: select each privilege
    cell and choose the level.

![Issue Coordinator, Supplier Issue row: Create, Read, Write, Append and Append To at Business Unit; Delete and Assign None.](images/image36.png)

**Figure 36.** *Issue Coordinator, Supplier Issue row: Create, Read,
Write, Append and Append To at Business Unit; Delete and Assign None.*

7.  Search *Corrective Action* and set its row.

![Issue Coordinator, Corrective Action row. Append To stays None.](images/image37.png)

**Figure 37.** *Issue Coordinator, Corrective Action row. Append To
stays None.*

8.  Search *Supplier* and set Read and Append To to **Organization**.

![Issue Coordinator, Supplier row: Read and Append To at Organization.](images/image38.png)

**Figure 38.** *Issue Coordinator, Supplier row: Read and Append To at
Organization.*

9.  Select **Save + close**.

> **✓ You should see:** A green banner **Privileges are updated!**

## 11.3 Create the Operations Manager and Read-only Auditor roles

1.  In **Security roles**, select **Issue Coordinator**, then **Copy
    security role** (in the **…** menu if not on the command bar).

2.  Enter Name *Operations Manager*, Description *Read operational
    records and update oversight fields*, Applies to *Supplier Issue
    Lab*, Summary *Read and limited write on supplier tables*. Select
    **Copy**.

![Copy role panel for Operations Manager.](images/image39.png)

**Figure 39.** *Copy role panel for Operations Manager.*

3.  Open **Operations Manager** and change the three rows to match 11.1.
    Remove Create, Append and Append To.

![Operations Manager, Supplier Issue: Create None, Read Organization, Write Business Unit.](images/image40.png)

**Figure 40.** *Operations Manager, Supplier Issue: Create None, Read
Organization, Write Business Unit.*

![Operations Manager, Supplier: Read Organization only.](images/image41.png)

**Figure 41.** *Operations Manager, Supplier: Read Organization only.*

![Operations Manager, Corrective Action: Read Organization, Write Business Unit.](images/image42.png)

**Figure 42.** *Operations Manager, Corrective Action: Read
Organization, Write Business Unit.*

4.  Save the role. Then copy **Operations Manager** to create *Read-only
    Auditor* (Description *Read relevant records and history; no create,
    update or delete*).

![Copy role panel for Read-only Auditor.](images/image43.png)

**Figure 43.** *Copy role panel for Read-only Auditor.*

5.  Open **Read-only Auditor** and set **Write** to **None** on Supplier
    Issue and Corrective Action, so all three tables are Read:
    Organization only.

6.  Select the **Miscellaneous privileges** tab, search *audit*, and set
    **View Audit History** and **View Audit Summary** to
    **Organization**. Leave every **Delete Audit** privilege at
    **None**. Save.

## 11.4 Add the roles to the solution

1.  Return to **make.powerapps.com → Solutions → Supplier Issue
    Management Lab**. Select **Objects** in the left pane; the Overview
    page does not show **Add existing**.

2.  Select **Add existing → Security → Security role**, use **Search**
    in the panel to find and tick **Issue Coordinator**, **Operations
    Manager** and **Read-only Auditor**, then select **Add**. Select
    **Publish all customizations**. If **Security** isn't listed, use
    **More → Security role**. If a role is missing from the panel, set
    the business unit filter at the top of the panel to the root
    business unit (usually the same name as your environment). If it is
    still missing, check that you saved the role in 11.2 or 11.3 in the
    Phase 2 Lab environment.

> **✓ You should see:** The three roles appear in the solution's Objects
> list.

## 11.5 Assign roles to test users

1.  In the admin center environment **Settings**, select **Users +
    permissions → Users**. If you are on the admin center Home page,
    select **Manage → Environments**, select the environment name
    **Phase 2 Lab** (not the circle next to it), then select
    **Settings** on the command bar. Shortcut: on the environment page,
    the Access card has **Users → See all**.

2.  Select the first approved test user, then **Manage security roles**.
    Use only the test accounts supplied by your instructor. Do not use
    your own account, colleagues' accounts or system accounts such as
    Support User. If a test user isn't listed, select **+ Add user** and
    search by email.

3.  Tick **one** lab role plus **Basic User**, and select **Save**.

![Manage security roles with Issue Coordinator ticked for one test user.](images/image44.png)

**Figure 44.** *Manage security roles with Issue Coordinator ticked for
one test user.*

4.  Repeat for the other two test users, giving each a **different** lab
    role. Never assign lab roles to your own admin account:
    administrator privileges would hide the result of the test.

> ⚠️ **IMPORTANT:** One role per test user. If a user holds two lab roles, Dataverse combines their privileges and the test proves nothing.

## 11.6 Test each role

1.  Open a private (InPrivate or Incognito) browser window and sign in
    to make.powerapps.com as the first test user. Check that
    **Environment** (top right) shows **Phase 2 Lab**, then select
    **Tables**, select **All** and search for supplier.

2.  Open each of the three tables and try to view, create, edit and
    delete a row. Record what happens. On each table, select **Edit**
    (or **Data**) to open the rows, then test: **View** (do rows
    appear?), **Create** (**+ New row**), **Edit** (change one value and
    save) and **Delete** (only a row you created). Record **Allowed** or
    **Blocked** with the exact error message, and compare with the table
    below.

3.  Repeat for the other test users. Close the private window completely
    before signing in as the next user. If access is blocked before you
    reach the tables, check the user also has **Basic User**, then sign
    out and back in (role changes can take a few minutes).

| **Role**           | **Expected result**                                                                                                             |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------|
| Issue Coordinator  | Can read all suppliers but not edit them; can create and edit issues and actions in their business unit; cannot delete anything |
| Operations Manager | Can read everything; can edit issues and actions in their business unit; cannot create or delete                                |
| Read-only Auditor  | Can read everything and view audit history; cannot create, edit or delete anything                                              |

> 📝 **NOTE:** Hiding buttons, forms or views is **not** a security control. Only security roles restrict access to the data itself, including through flows, the API and Copilot Studio.

## 11.7 Explain the scope choice

The tables are user-or-team owned. Coordinators work within their own
business unit, so Business Unit scope lets them maintain their unit's
issues without editing another unit's records. Managers and auditors
need wider visibility, so they read at Organization scope. Write your
own one-paragraph justification in your lab notes.

# Part 12 — Test the solution

**Time:** 20 minutes

Run each test, record **Pass** or **Fail**, and attach a screenshot or
short note as evidence. Use the solution's model-driven app or the table
data view.

| **Test**                  | **Action**                                                          | **Expected result**                                                        | **Result** |
|---------------------------|---------------------------------------------------------------------|----------------------------------------------------------------------------|------------|
| T1 Required supplier data | Create a supplier with Supplier Name or Supplier Reference blank    | The row cannot be saved                                                    |            |
| T2 Controlled choices     | Open Severity and Issue Status on any issue                         | Only the configured values are offered                                     |            |
| T3 Supplier relationship  | Create an issue and select **Northstar Components**                 | The issue appears under Northstar Components' related issues               |            |
| T4 Multiple actions       | Add a new corrective action to ISS-2001                             | ISS-2001 now has four actions; Open Actions shows 4 after refresh          |            |
| T5 Date validation        | On ISS-2010, set Target Resolution Date earlier than Date Reported  | Rule B blocks the save with its message, or the documented gap is recorded |            |
| T6 Closure evidence       | On ISS-2001, set Issue Status to Closed with Closure Evidence blank | Rule A blocks the save with its message                                    |            |
| T7 Duplicate reference    | Create a supplier with Supplier Reference **SUP-1001**              | Supplier Reference Key blocks the duplicate                                |            |
| T8 Overdue visibility     | Sort Supplier Issues by Days to Target                              | Open issues past their target show negative values                         |            |
| T9 Read-only role         | As the Read-only Auditor, try to edit ISS-2001                      | The auditor can read but cannot save changes                               |            |

## 

## 

## 

## 

## 

## Discuss: where this data goes next

- **Power Apps:** which screens would an Issue Coordinator need, and
  which columns would each use?

- **Power Automate:** what should happen automatically when a Critical
  issue is created, or an action becomes Blocked?

- **Copilot Studio:** what questions should an agent answer from this
  data (for example *Which critical issues are past target?*), and which
  security role should its users hold?

- **ALM:** what would you export to a Test environment, and what stays
  behind (for example, the sample data)?

## Lab notes checklist

- Environment, solution name and publisher prefix

- Design decisions: ownership, local vs global choices, alternate keys,
  date behavior

- Business rule status and any documented gaps

- Import results: rows loaded, rows rejected and the fix

- Access design and role test results

- Test table T1–T9 with evidence

- Solution Objects list shows 3 tables, 2 dataflows and 3 security roles
