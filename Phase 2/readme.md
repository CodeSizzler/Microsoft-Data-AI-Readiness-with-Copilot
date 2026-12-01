# Phase 2 — Integration and Automation: Dataverse, Power Apps, Power Automate & Copilot Studio

Hands-on lab manuals and companion data for Phase 2 of the *Microsoft Data & AI Readiness with Copilot* program. Phase 2 builds the governed data layer in **Microsoft Dataverse**, puts a **Power Apps canvas app** on top of it, automates the process with **Power Automate**, **AI Builder** and **connectors**, and finally puts a **Copilot Studio** agent in front of it all, grounded in knowledge and acting on Dataverse through flows.

## 📂 Day-wise Structure

| Day | Focus | Lab Manual | Companion Data | Est. Time |
| :--- | :--- | :--- | :--- | :--- |
| **Day 1** | **Microsoft Dataverse** — Supplier Issue Management | [Lab 1 — Dataverse](Day%201%20-%20Dataverse/Lab_1_Dataverse.md) | [Lab_1_Data.xlsx](Day%201%20-%20Dataverse/Lab_1_Data.xlsx) | 3 – 3.5 hrs |
| **Day 2** | **Power Apps** — Employee Leave Management canvas app | [Lab 2 — Power Apps](Day%202%20-%20Power%20Apps/Lab_2_Power_Apps.md) | [Lab_2_Data.xlsx](Day%202%20-%20Power%20Apps/Lab_2_Data.xlsx) | 3 – 3.5 hrs |
| **Day 3** | **Power Automate** — Invoice intake: approvals, error handling, AI Builder and connectors | [Lab A — Power Automate](Day%203%20-%20Power%20Automate/Lab_3A_Power_Automate.md)<br>[Lab B — AI Builder & Connectors](Day%203%20-%20Power%20Automate/Lab_3B_AI_Builder_and_Connectors.md) | — (you create the data in the lab) | Lab A: ~3 hrs + 45 min demos<br>Lab B: ~3 hrs |
| **Day 4** | **Copilot Studio** — Internal support agent with Dataverse and Power Automate | [Lab 4 — Copilot Studio with Dataverse Integration](Day%204%20-%20Copilot%20Studio%20Integration/Lab_4_Copilot_Studio_Dataverse.md) | — (you create the data in the lab) | ~3 hrs |

```text
Phase 2/
├── readme.md
├── Day 1 - Dataverse/
│   ├── Lab_1_Dataverse.md
│   ├── Lab_1_Data.xlsx
│   └── images/
├── Day 2 - Power Apps/
│   ├── Lab_2_Power_Apps.md
│   ├── Lab_2_Data.xlsx
│   └── images/
├── Day 3 - Power Automate/
│   ├── Lab_3A_Power_Automate.md
│   ├── Lab_3B_AI_Builder_and_Connectors.md
│   └── images/
└── Day 4 - Copilot Studio Integration/
    ├── Lab_4_Copilot_Studio_Dataverse.md
    └── images/
```

## 🗓️ Day 1 — Microsoft Dataverse

**Scenario:** Supplier Issue Management — tables, relationships, validation, import and security.

**What you build**
- A solution (*Supplier Issue Management Lab*) that carries every component for ALM
- Three related tables: **Supplier**, **Supplier Issue** and **Corrective Action**, with choices and lookups
- Alternate keys for duplicate-safe imports
- Business rules, a rollup column and a formula column
- Dataflows that import and validate the sample data (36 suppliers, 40 issues, 60 corrective actions)
- Least-privilege security roles: **Issue Coordinator**, **Operations Manager**, **Read-only Auditor**

**Learning objectives**
1. Explain Dataverse as the governed data foundation for Power Platform
2. Model business data with tables, columns, relationships, choices and alternate keys
3. Enforce and surface logic with business rules, rollup and formula columns
4. Configure security roles and row-level access
5. Organise work in a solution for application lifecycle management (ALM)
6. Explain how Dataverse integrates with Power Apps, Power Automate and Copilot Studio

## 🗓️ Day 2 — Power Apps

**Scenario:** Employee Leave Management — a canvas app on Microsoft Dataverse.

**What you build**
- A **Leave Request** Dataverse table loaded from the companion workbook
- A three-screen canvas app: Home dashboard, searchable/filterable Requests list, and a validated request form
- Power Fx logic using variables, collections, `Filter`, `Search`, `SubmitForm` and notifications
- An AI-assisted build using natural-language app/table generation
- A responsive layout, then publish and share the app with the right data access

**Lab parts**

| Part | Topic |
| :--- | :--- |
| A | Canvas vs. model-driven apps |
| B | Create the Dataverse data model and load sample data (Steps 1–4) |
| C | Build the canvas app (Steps 5–11) |
| D | Connectors and other data sources |
| E | AI-assisted app building with natural language |
| F | Responsive design, publishing and sharing |
| G | Test the app and record evidence |

## 🗓️ Day 3 — Power Automate

**Scenario:** Invoice intake — an invoice row in Dataverse starts an approval, and AI reads invoices that arrive as PDFs.

### Lab A — Power Automate

**What you build**
- A solution (*Invoice Automation Lab*) with its own publisher (prefix *inv*)
- An **Invoice** table with vendor, currency, total and an **Approval Status** choice
- **INV - Invoice Approval**: a cloud flow that starts when an invoice is created, asks a manager to approve anything above a limit, and writes **Approved** or **Rejected** back with an expression
- A second flow with **Try / Catch** scopes, *run after* settings and a retry policy
- Instructor demos: **Run a prompt** in a flow, a Copilot Studio agent calling a flow, and desktop flows (RPA)

**Lab parts**

| Part | Topic |
| :--- | :--- |
| 1 | Create a publisher and a solution |
| 2 | Create the Invoice table and its columns |
| 3 | Put the new columns on the form |
| 4 | Build the approval flow (trigger, variable, condition, approval, expression) |
| 5 | Test the flow end to end |
| 6 | Error handling: Try / Catch, run after, retry policy |
| 7 | AI and agents in flows (instructor demo) |
| 8 | Desktop flows (instructor demo) |

### Lab B — AI Builder & Connectors

Builds on the **Invoice** table and approval flow from Lab A (finish Lab A Parts 1–5 first).

**What you build**
- **INV - Read Invoice PDF**: a flow that reads an invoice PDF from OneDrive with the prebuilt AI Builder invoice model and adds it to Dataverse
- An AI prompt that picks a spend category, used in a flow and (optionally) a canvas app
- An **Exchange Rates** custom connector that converts invoice totals to USD
- A walk-through of data policies (DLP) and licensing, and an export of the finished solution

**Lab parts**

| Part | Topic |
| :--- | :--- |
| 1 | AI Builder model types |
| 2 | Read an invoice PDF in a flow |
| 3 | A prompt that picks a spend category |
| 4 | Standard vs premium connectors |
| 5 | Build a custom connector |
| 6 | Governance and licensing (data policies, licences) |
| 7 | Add everything to the solution and export |

## 🗓️ Day 4 — Copilot Studio

**Scenario:** Internal support agent — answers IT and policy questions from approved knowledge and submits access requests that a manager approves.

**What you build**
- An **Internal Support Agent** in Copilot Studio, grounded in an uploaded knowledge file
- A solution (*Internal Support Agent Lab*, prefix *trn*) with an **IT Request** Dataverse table
- An **Access Request** topic that tells information requests from action requests and collects the details it needs
- A Dataverse **List rows** tool that finds existing requests before creating a new one
- **Submit IT Access Request**: a flow the agent calls, which only reports success when the row is created
- **Process IT Access Approval**: a flow that sends each request to a manager and writes the decision back
- Escalation to a human, publishing to a channel, and a test plan for success, failure and escalation paths

**Lab parts**

| Part | Topic |
| :--- | :--- |
| Setup | Create the agent, the solution and the IT Request table |
| 1 | Configure knowledge |
| 2 | Define the topic and collect information |
| 3 | Add a tool to retrieve business records |
| 4 | Flow 1: a controlled action |
| 5 | Flow 2: human approval |
| 6 | Permissions and human escalation |
| 7 | Publish, embed and API tool |
| 8 | Testing |
| 9 | Patterns: skills, tools and agent-to-agent (A2A) |

## ✅ Prerequisites

- Access to the training environment with a Dataverse database (provided by the instructor)
- A Microsoft work or school training account with the **Environment Maker** role
- For Day 4: a **Copilot Studio** licence in the same environment
- For Day 3: **Power Automate Premium** and **Power Apps Premium** licences, and **AI Builder** capacity for Lab B
- **System Administrator** rights (or instructor support) for the security role steps in Lab 1
- Two or three approved test user accounts for security and sharing tests
- The companion workbook for each lab, downloaded from the Day folder (Day 3 has none: you create the invoices in the lab)

## 📝 How to Use the Lab Manuals

- **Numbered steps** are actions — do them in order. **Bold** text is something you click; *italic* text is something you type exactly.
- **✓ You should see** lines describe the expected result. If your screen differs, stop and fix it before moving on.
- **✅ Checkpoint** callouts at the end of each part list what must be true before you continue.
- Code blocks contain Power Fx formulas (Lab 2) and Power Automate expressions (Day 3) — copy them exactly.
- Screenshots come from the instructor's environment; your publisher prefix, environment name and business unit will differ.
