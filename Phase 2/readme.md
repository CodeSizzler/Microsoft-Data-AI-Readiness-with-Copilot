# Phase 2 — Power Platform Foundations: Dataverse & Power Apps

Hands-on lab manuals and companion data for Phase 2 of the *Microsoft Data & AI Readiness with Copilot* program. Phase 2 builds the governed data layer in **Microsoft Dataverse** and then puts a **Power Apps canvas app** on top of it.

## 📂 Day-wise Structure

| Day | Focus | Lab Manual | Companion Data | Est. Time |
| :--- | :--- | :--- | :--- | :--- |
| **Day 1** | **Microsoft Dataverse** — Supplier Issue Management | [Lab 1 — Dataverse](Day%201%20-%20Dataverse/Lab_1_Dataverse.md) | [Lab_1_Data.xlsx](Day%201%20-%20Dataverse/Lab_1_Data.xlsx) | 3 – 3.5 hrs |
| **Day 2** | **Power Apps** — Employee Leave Management canvas app | [Lab 2 — Power Apps](Day%202%20-%20Power%20Apps/Lab_2_Power_Apps.md) | [Lab_2_Data.xlsx](Day%202%20-%20Power%20Apps/Lab_2_Data.xlsx) | 3 – 3.5 hrs |

```text
Phase 2/
├── readme.md
├── Day 1 - Dataverse/
│   ├── Lab_1_Dataverse.md
│   ├── Lab_1_Data.xlsx
│   └── images/
└── Day 2 - Power Apps/
    ├── Lab_2_Power_Apps.md
    ├── Lab_2_Data.xlsx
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

## ✅ Prerequisites

- Access to the training environment with a Dataverse database (provided by the instructor)
- A Microsoft work or school training account with the **Environment Maker** role
- **System Administrator** rights (or instructor support) for the security role steps in Lab 1
- Two or three approved test user accounts for security and sharing tests
- The companion workbook for each lab, downloaded from the Day folder

## 📝 How to Use the Lab Manuals

- **Numbered steps** are actions — do them in order. **Bold** text is something you click; *italic* text is something you type exactly.
- **✓ You should see** lines describe the expected result. If your screen differs, stop and fix it before moving on.
- **✅ Checkpoint** callouts at the end of each part list what must be true before you continue.
- Code blocks in Lab 2 contain Power Fx formulas — copy them exactly.
- Screenshots come from the instructor's environment; your publisher prefix, environment name and business unit will differ.
