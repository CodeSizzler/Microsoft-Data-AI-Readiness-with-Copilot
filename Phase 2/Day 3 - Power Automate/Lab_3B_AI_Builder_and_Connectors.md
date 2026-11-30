# Lab B — AI Builder & Connectors

Invoice intake: read invoices with AI, call an outside API, govern and package

**Environment:** Phase 2 Lab · **Solution:** Invoice Automation Lab (from Lab A)

**Time:** about 3 hours

**Before you start:** finish Lab A Parts 1–5. You need the **Invoice** table.

**You need:** a lab account with Power Apps Premium, AI Builder capacity and Power Automate Premium.

**How to read this guide**

- Each step is one action. Do the steps in order.

- **Bold** text is the exact name of a button, field or menu on screen.

- "✓ You should see" tells you what the screen shows when the step worked.

- Each part is marked **Portal-verified** or **Documented**. In this lab most parts are **Documented**: your instructor checks the screen names before class.

# What you will build

| **Part** | **What you do** | **Status** |
|----|----|----|
| 1 | Know the AI Builder model types (documents, text, prediction) | Documented |
| 2 | Read an invoice PDF with the prebuilt invoice model in a flow | Documented |
| 3 | Use a prompt to pick a spend category, in a flow and in an app | Documented (the Run a prompt action is portal-checked) |
| 4 | Standard vs premium connectors | Portal-verified (Premium label) |
| 5 | Build a custom connector to an exchange-rate API | Documented |
| 6 | Governance and licensing, including a data policy walk-through (do not save) | Documented |
| 7 | Add the AI Builder items and the connector to the solution and export it | Documented |

# Part 1 — AI Builder model types

**■ Documented — written from Microsoft Learn; check the screen names before class**

| **Type** | **What it does** | **Invoice example** | **Training?** |
|----|----|----|----|
| Document processing | Reads fields and tables from documents | Vendor, invoice number, total from a PDF | Prebuilt invoice model: no. Custom: yes (5+ samples per layout) |
| Text (prompts) | Reads or writes text with a generative AI prompt | Pick a spend category from a description | No — you write an instruction |
| Text (classic) | Sentiment, key phrases, category classification | Detect an angry vendor email | Prebuilt: no. Custom classification: yes |
| Prediction | Predicts an outcome from past Dataverse rows | Will this invoice be paid late? | Yes — needs historical rows (instructor demo) |

Where to find them: **make.powerautomate.com** \> **AI hub** \> **AI models** (models) and **Prompts** (prompts).

# Part 2 — Read an invoice PDF in a flow

**■ Documented — written from Microsoft Learn; check the screen names before class**

## 2.1 Prepare a test invoice

1.  On your own PC, open Word and type a simple invoice:

    - **Al Noor Supplies** · Invoice No: **INV-2001** · Date: today

    - Line: Laptop support contract — **12,500.00 SAR**

    - Total: **12,500.00 SAR**

2.  Save it as a PDF named INV-2001.pdf.

3.  Open **OneDrive** with your lab account. Create a folder named Invoices In. Do not upload the file yet.

> 📝 **Why on your own PC?**
>
> The lab browser used by the instructor cannot upload files. Your own browser can.

## 2.2 Build the flow

1.  In your solution, select **New** \> **Automation** \> **Cloud flow** \> **Automated**.

2.  Name it INV - Read Invoice PDF. Choose the trigger **When a file is created** (OneDrive for Business). Select **Create**.

3.  Set **Folder** to /Invoices In.

4.  Add the action **Extract information from invoices** (AI Builder).

5.  Set **Invoice file** to **File content** from the trigger.

6.  Add the action **Add a new row** (Microsoft Dataverse). Set **Table name** to **Invoices**.

7.  Map the fields from Dynamic content:

| **Invoice column** | **AI Builder output**  |
|--------------------|------------------------|
| Invoice Number     | Invoice ID             |
| Vendor Name        | Vendor name            |
| Total Amount       | Invoice total (number) |
| Currency Code      | type SAR               |

8.  Select **Save**.

9.  Upload **INV-2001.pdf** to the **Invoices In** folder.

    **✓ You should see:** A new run that succeeds within a minute or two, and a new invoice row **INV-2001** for **12,500**.

    **✓ You should see:** Because 12,500 is above 10,000, **INV - Invoice Approval** from Lab A also starts and sends an approval.

> 📝 **If a field is empty**
>
> Open the run and select **Extract information from invoices**. Look at **Outputs**. Each field has a **confidence** score. If the field is blank, the PDF text may be an image — re-save the PDF from Word.

# Part 3 — A prompt that picks a spend category

**■ Documented — written from Microsoft Learn; check the screen names before class**

## 3.1 Create the prompt

1.  Go to **make.powerautomate.com** \> **AI hub** \> **Prompts** \> **Build your own prompt**.

2.  Name it Invoice spend category.

3.  Type the instruction:

```text
Read this invoice description and return one word only:
IT, Facilities, Travel, Services or Other.
Description:
```

4.  After "Description: " select **+ Add content** \> **Text**. Name the input Description.

5.  Give the input a sample value: Laptop support contract.

6.  Select **Test**.

    **✓ You should see:** The response is **IT**.

7.  Select **Save**.

## 3.2 Use it in a flow

1.  Open **INV - Read Invoice PDF** with **Edit**.

2.  After **Extract information from invoices**, add **Run a prompt**. (It is listed under **AI capabilities** — portal-checked.)

3.  Select **Invoice spend category**. Set **Description** to the line item description from the AI Builder output.

4.  Use the prompt's **Text** output where you need it, for example in the approval **Details** in Lab A.

## 3.3 Use it in a canvas app (optional)

1.  Create a canvas app. Select **Data** \> **Add data** \> **AI models**, and add **Invoice spend category**.

2.  Add a **Text input** named txtDesc, a **Button** and a **Label**.

3.  Set the button **OnSelect** to:

```text
Set(varCategory, 'Invoice spend category'.Predict(txtDesc.Text).Text)
```

4.  Set the label **Text** to varCategory.

5.  Play the app, type Hotel in Riyadh for audit team, and select the button.

    **✓ You should see: Travel**.

> 📝 **Check the formula**
>
> Type the formula and let the formula bar suggest the input name. If your prompt has a named input, the bar shows the exact form to use.

# Part 4 — Standard vs premium connectors

**■ Portal-verified — built and run in Phase 2 Lab on 28 Nov 2026**

When you add an action, premium connectors carry a **Premium** label (a diamond in the new designer). You saw this on **Microsoft Dataverse** in Lab A.

![Microsoft Dataverse actions are labelled Premium](images/lab3b-01.png)

*Figure 1. Microsoft Dataverse actions are labelled Premium*

| **Connector in these labs** | **Tier** | **Licence needed to run** |
|----|----|----|
| Standard approvals, Office 365 Outlook, OneDrive for Business | Standard | Any Microsoft 365 licence with Power Automate |
| Microsoft Dataverse | Premium | Power Automate Premium (or Power Apps Premium for app-triggered flows) |
| AI Builder | Premium | Premium licence plus AI Builder credits |
| HTTP and any custom connector | Premium | Power Automate Premium |

- A flow that uses even one premium connector is a premium flow.

- An automated or scheduled flow runs on the **owner's** licence. An instant flow runs on the licence of the **person who runs it** (Lab A showed "The user who runs the flow").

# Part 5 — Build a custom connector

**■ Documented — written from Microsoft Learn; check the screen names before class**

You will connect to a free exchange-rate API, so an invoice in SAR can also show its value in USD. The API needs no key.

> 📝 **Instructor: test the API first**
>
> Open https://open.er-api.com/v6/latest/SAR in a browser. It should return JSON with "result": "success" and a rates list. If it does not, use another public API and change the values below.

## 5.1 General

1.  In your solution, select **New** \> **Automation** \> **Custom connector**. (The menu item is portal-checked.)

2.  Name it Exchange Rates. Select **Create from blank**.

3.  On the **General** tab, set:

    - **Scheme:** HTTPS

    - **Host:** open.er-api.com

    - **Base URL:** /

4.  Select **Security** at the bottom.

## 5.2 Security

1.  Set **Authentication type** to **No authentication**.

2.  Select **Definition**.

## 5.3 Definition

1.  Select **+ New action**.

2.  Set **Summary** to Get rates, **Description** to Get exchange rates for a base currency, and **Operation ID** to GetRates.

3.  Under **Request**, select **+ Import from sample**.

4.  Set **Verb** to **GET** and **URL** to:

```text
https://open.er-api.com/v6/latest/{base}
```

5.  Select **Import**.

    **✓ You should see: base** listed under **Path**.

6.  Under **Response**, select **default** \> **Import from sample**. Paste this into **Body** and select **Import**:

```text
{ "result": "success", "base_code": "SAR", "rates": { "USD": 0.2666, "AED": 0.9793 } }
```

7.  Select **Create connector** at the top.

## 5.4 Test

1.  Select the **Test** tab. Select **+ New connection**, then **Create**.

2.  Select **Get rates**. Set **base** to SAR. Select **Test operation**.

    **✓ You should see: Response** status **200** and a body with **rates**.

## 5.5 Use it in a flow

1.  In any flow, add an action. Select the **Custom** tab. Select **Exchange Rates** \> **Get rates**.

2.  Set **base** to **Currency Code** from Dynamic content.

3.  Add **Compose** with this expression to get the USD value:

```text
mul(float(triggerOutputs()?['body/inv_totalamount']), float(body('Get_rates')?['rates']?['USD']))
```

# Part 6 — Governance and licensing

**■ Documented — written from Microsoft Learn; check the screen names before class**

## 6.1 Data policies (DLP)

A data policy (DLP) decides which connectors can be used together. You will look at one but **not save it**. This tenant has no data policies, and saving one could stop other people's flows.

1.  Go to **admin.powerplatform.microsoft.com**.

2.  Select **Security** \> **Data and privacy** \> **Data policy** (in older menus: **Policies** \> **Data policies**).

3.  Select **+ New policy**. Name it Invoice Lab — demo only.

4.  Look at the three groups: **Business**, **Non-business** and **Blocked**.

5.  Search for **Microsoft Dataverse** and see which group it is in.

6.  Go to the **Custom connectors** step of the wizard. This is where rules for connectors like **Exchange Rates** are set.

7.  Notice: connectors in **Business** cannot be used in the same flow as connectors in **Non-business**.

8.  Select **Cancel**. **Do not select Create policy.**

> ⚠️ **Do not save**
>
> Data policies apply at tenant or environment level. Only an administrator should create them, with a plan.

## 6.2 Licensing quick reference

| **Need** | **Licence** |
|----|----|
| Run flows with standard connectors only | Included with Microsoft 365 |
| Run flows with Dataverse, AI Builder, HTTP or custom connectors | Power Automate Premium (per user) |
| Attended desktop flows (RPA) | Power Automate Premium |
| Unattended desktop flows | Power Automate Process (per bot) |
| AI Builder models and prompts | AI Builder credits (included capacity with Premium plans, plus add-ons) |

Licence names and included capacity change. Check the current **Power Platform Licensing Guide** before quoting them to a customer.

# Part 7 — Add everything to the solution and export

**■ Documented — written from Microsoft Learn; check the screen names before class**

1.  Open **Solutions** \> **Invoice Automation Lab**.

2.  Check the list. The custom connector, flows and connection references made inside the solution are already there.

3.  Select **Add existing** \> **AI** \> **AI prompt**, and add **Invoice spend category**. (If you built a custom AI model, use **AI model** too.)

4.  Select **Publish all customizations**.

5.  Select **Export solution**. Choose **Managed** for a test or production environment, or **Unmanaged** to keep editing.

    **✓ You should see:** A .zip file downloads. It contains the table, flows, connector, prompt and connection references — but not the connections or data.

> 📝 **Connection references**
>
> When you import the solution into another environment, you are asked to pick a connection for each connection reference. That is why flows built in a solution use connection references.

# Checklist

| **Check** | **Done** |
|----|----|
| Uploading INV-2001.pdf creates an invoice row with vendor, number and total | ☐ |
| The prompt returns IT for "Laptop support contract" | ☐ |
| The Exchange Rates connector test returns status 200 | ☐ |
| You walked through a data policy and selected Cancel | ☐ |
| The solution exports as a .zip | ☐ |
