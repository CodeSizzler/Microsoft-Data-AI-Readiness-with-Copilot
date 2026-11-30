# Lab A — Power Automate

Invoice intake: triggers, variables, expressions, approvals, error handling

**Environment:** Phase 2 Lab · **Solution:** Invoice Automation Lab

**Time:** about 3 hours (Parts 1–6), plus 45 minutes of instructor demos (Parts 7–8)

**You need:** a lab account with Power Automate Premium and Power Apps Premium (your instructor has checked this)

**How to read this guide**

- Each step is one action. Do the steps in order.

- **Bold** text is the exact name of a button, field or menu on screen.

- "✓ You should see" tells you what the screen shows when the step worked.

- Copy the expressions in grey boxes exactly as written.

- Each part is marked **Portal-verified** (built and run in Phase 2 Lab on 28 Nov 2026) or **Documented** (written from Microsoft documentation; your instructor will confirm the screen names).

# What you will build

An invoice arrives as a row in a Dataverse table. A cloud flow starts when the row is created. If the total is above a limit, the flow asks a manager to approve it. Then it writes **Approved** or **Rejected** back to the invoice. A second flow shows how to catch an error so the run does not stop.

| **Part** | **What you do** | **Status** |
|----|----|----|
| 1 | Create a publisher and a solution | Portal-verified |
| 2 | Create the Invoice table and its columns | Portal-verified |
| 3 | Put the new columns on the form | Portal-verified |
| 4 | Build the approval flow (trigger, variable, condition, approval, expression) | Portal-verified |
| 5 | Test the flow end to end | Portal-verified |
| 6 | Add error handling (Try / Catch, run after, retry policy) | Portal-verified (retry policy: Documented) |
| 7 | Add AI to a flow (Run a prompt) and call a flow from an agent | Documented |
| 8 | Desktop flows (RPA) — instructor demo only | Documented |

> 📝 **Two flow designers**
>
> Power Automate has a **classic** designer and a **new** designer. Both build the same flow.
>
> - When you create a flow from inside a solution, the **classic** designer may open. Parts 4 and 5 use it.
>
> - When you open a saved flow with **Edit**, the **new** designer opens. It has a **New designer** switch at the top right. Part 6 uses it.
>
> If your screen looks different from a picture, check the switch at the top right.

# Part 1 — Create a publisher and a solution

**■ Portal-verified — built and run in Phase 2 Lab on 28 Nov 2026**

A solution is a box that holds everything you build. You can move it to another environment later.

1.  Go to **make.powerapps.com**.

2.  At the top right, check that **Environment** shows **Phase 2 Lab**.

3.  In the left menu, select **Solutions**.

4.  Select **New solution**.

5.  Under **Publisher**, select **+ New publisher**.

6.  Fill in the publisher:

    - **Display name:** Invoice Lab Publisher

    - **Name:** invoicelabpublisher

    - **Prefix:** inv

7.  Select **Save**.

![New publisher with prefix inv](images/lab3a-01.png)

*Figure 1. New publisher with prefix inv*

8.  Fill in the solution:

    - **Display name:** Invoice Automation Lab

    - **Publisher:** Invoice Lab Publisher

9.  Select **Create**.

![New solution form](images/lab3a-02.png)

*Figure 2. New solution form*

> **✓ You should see:** The empty solution **Invoice Automation Lab** opens.

![The new, empty solution](images/lab3a-03.png)

*Figure 3. The new, empty solution*

# Part 2 — Create the Invoice table

**■ Portal-verified — built and run in Phase 2 Lab on 28 Nov 2026**

1.  In your solution, select **New** \> **Table** \> **Table (advanced properties)**.

2.  Set **Display name** to Invoice. Leave **Plural name** as Invoices.

![Table properties](images/lab3a-04.png)

*Figure 4. Table properties*

3.  Select the **Primary column** tab.

4.  Set **Display name** to Invoice Number.

![Primary column renamed to Invoice Number](images/lab3a-05.png)

*Figure 5. Primary column renamed to Invoice Number*

5.  Select **Save**. Wait until the table opens.

## Add four columns

Add each column with **New** \> **Column** (or **+ New column**). Fill in the values from this table, then select **Save**.

| **Display name** | **Data type**      | **Notes**           |
|------------------|--------------------|---------------------|
| Vendor Name      | Text \> Plain text | —                   |
| Currency Code    | Text \> Plain text | Example value: SAR  |
| Total Amount     | Number \> Decimal  | —                   |
| Approval Status  | Choice \> Choice   | See the steps below |

![A plain-text column](images/lab3a-06.png)

*Figure 6. A plain-text column*

![Choosing Number \> Decimal](images/lab3a-07.png)

*Figure 7. Choosing Number \> Decimal*

### Approval Status (choice column)

1.  Select **+ New column**. Set **Display name** to Approval Status.

2.  Set **Data type** to **Choice** \> **Choice**.

3.  Under **Sync with global choice?** select **No**.

4.  Type these six choices, one per row. Use **+ New choice** to add a row.

    - Submitted

    - Pending Finance

    - Pending Manager

    - Approved

    - Rejected

    - Error

5.  Set **Default choice** to **Submitted**.

6.  Write down the **Value** next to **Approved** and **Rejected**. You need them in Part 4.

7.  Select **Save**.

![The six choices. In this lab Approved = 826,570,003 and Rejected = 826,570,004.](images/lab3a-08.png)

*Figure 8. The six choices. In this lab Approved = 826,570,003 and Rejected = 826,570,004.*

> **✓ You should see:** Your columns are in the list.

![The column list](images/lab3a-09.png)

*Figure 9. The column list*

> 📝 **Your numbers may be different**
>
> The Value numbers come from your publisher. If yours are not 826570003 and 826570004, use your own numbers in Part 4.

# Part 3 — Put the new columns on the form

**■ Portal-verified — built and run in Phase 2 Lab on 28 Nov 2026**

New columns do not appear on the form by themselves. Add them now so you can type an invoice in Part 5.

1.  In your solution, open **Tables** \> **Invoice**.

2.  Under **Data experiences**, select **Forms**.

3.  Open the form named **Information** (type **Main**).

4.  In the left pane, select **Table columns**.

5.  Click each of these columns once. Each click adds it to the form:

    - **Vendor Name**

    - **Currency Code**

    - **Total Amount**

    - **Approval Status**

![The form designer after adding the four columns](images/lab3a-10.png)

*Figure 10. The form designer after adding the four columns*

6.  Select **Save and publish**.

7.  If you see **Form out of date**, select **Overwrite their changes**, then **Apply**.

> 💡 **Tip**
>
> Do not use the **Update forms and views** list for this. It can hide custom columns. The form designer is the reliable way.

# Part 4 — Build the approval flow

**■ Portal-verified — built and run in Phase 2 Lab on 28 Nov 2026**

## 4.1 Create the flow and the trigger

1.  In your solution, select **New** \> **Automation** \> **Cloud flow** \> **Automated**.

![New \> Automation \> Cloud flow](images/lab3a-11.png)

*Figure 11. New \> Automation \> Cloud flow*

2.  Set **Flow name** to INV - Invoice Approval.

3.  In the trigger search box, type When a row is added and select **When a row is added, modified or deleted** (Microsoft Dataverse).

4.  Select **Create**.

![Build an automated cloud flow](images/lab3a-12.png)

*Figure 12. Build an automated cloud flow*

5.  If asked to sign in to Microsoft Dataverse, sign in with your lab account.

6.  Set the trigger fields:

    - **Change type:** Added

    - **Table name:** Invoices

    - **Scope:** Organization

![The configured trigger](images/lab3a-13.png)

*Figure 13. The configured trigger*

## 4.2 Add a variable for the approval limit

1.  Select **+ New step**. Search for Initialize variable and select it.

2.  Fill in:

    - **Name:** varThreshold

    - **Type:** Float

    - **Value:** 10000

![Initialize variable](images/lab3a-14.png)

*Figure 14. Initialize variable*

## 4.3 Add the condition

1.  Select **+ New step**. Search for Condition and select it.

2.  Click the left box. In **Dynamic content**, select **Total Amount**.

3.  Set the middle box to **is greater than**.

4.  Click the right box. In **Dynamic content**, under **Variables**, select **varThreshold**.

![Condition: Total Amount is greater than varThreshold](images/lab3a-15.png)

*Figure 15. Condition: Total Amount is greater than varThreshold*

## 4.4 Ask a manager to approve (If yes branch)

1.  In the **If yes** box, select **Add an action**.

2.  Search for Start and wait for an approval and select it (Standard approvals).

3.  In **Approval type**, open the list and **select** **Approve/Reject - First to respond**. Do not type it.

![Choose the approval type from the list](images/lab3a-16.png)

*Figure 16. Choose the approval type from the list*

4.  Set **Title**: type Manager approval needed: invoice then add **Invoice Number** from Dynamic content.

5.  Set **Assigned to** to your own lab email address.

6.  Click **Details**. Select **Expression**. Paste this expression, then select **OK**:

```text
concat('Vendor: ', coalesce(triggerOutputs()?['body/inv_vendorname'],'(not set)'), ' | Amount: ', formatNumber(float(coalesce(triggerOutputs()?['body/inv_totalamount'],0)),'N2'), ' ', coalesce(triggerOutputs()?['body/inv_currencycode'],'SAR'), ' | Submitted: ', formatDateTime(utcNow(),'dd MMM yyyy'))
```

- What it does: joins vendor, amount (with two decimals), currency and today's date into one line.

- coalesce puts in a default when a field is empty, so the flow does not fail.

![The expression editor](images/lab3a-17.png)

*Figure 17. The expression editor*

![The completed approval action](images/lab3a-18.png)

*Figure 18. The completed approval action*

> 📝 **If the OK button shows an error the first time**
>
> Close the message and select **OK** again. This happens sometimes on the first click.

## 4.5 Write the result back to the invoice

1.  Under the approval action, select **Add an action**.

2.  Search for Update a row and select it (Microsoft Dataverse). Note the **Premium** label.

![Microsoft Dataverse actions are Premium](images/lab3a-19.png)

*Figure 19. Microsoft Dataverse actions are Premium*

3.  Set **Table name** to **Invoices**.

4.  Set **Row ID**: from Dynamic content select **Invoice** (the row's unique ID).

5.  Select **Show advanced options**.

6.  Click **Approval Status**. Select **Expression**. Paste this, then select **OK**:

```text
if(equals(outputs('Start_and_wait_for_an_approval')?['body/outcome'], 'Approve'), 826570003, 826570004)
```

- What it does: if the manager selected Approve, set the status to Approved (826570003). Otherwise set it to Rejected (826570004).

- Use your own numbers from Part 2 if they are different.

![Update a row with the Approval Status expression](images/lab3a-20.png)

*Figure 20. Update a row with the Approval Status expression*

7.  Select **Save** at the top right.

    **✓ You should see: Your flow is ready to go.** at the top of the page.

# Part 5 — Test the flow

**■ Portal-verified — built and run in Phase 2 Lab on 28 Nov 2026**

1.  Open the Invoice form with the link your instructor gives you.

    - Instructor: use https://\<your-org\>.crm.dynamics.com/main.aspx?pagetype=entityrecord&etn=inv_invoice. Replace \<your-org\> with the environment URL from Power Platform admin center.

2.  Fill in:

    - **Invoice Number:** INV-1001

    - **Vendor Name:** Al Noor Supplies

    - **Currency Code:** SAR

    - **Total Amount:** 15000

3.  Select **Save**.

![A new invoice above the 10,000 limit](images/lab3a-21.png)

*Figure 21. A new invoice above the 10,000 limit*

4.  Go to **make.powerautomate.com** \> **My flows** \> **INV - Invoice Approval**.

    **✓ You should see:** A run under **28-day run history** with status **Running**. It waits for the approver.

![The run is waiting for the approval](images/lab3a-22.png)

*Figure 22. The run is waiting for the approval*

5.  In the left menu, select **Approvals**. Stay on the **Received** tab.

![The approval request arrives](images/lab3a-23.png)

*Figure 23. The approval request arrives*

6.  Select **Manager approval needed: invoice INV-1001**.

    **✓ You should see:** Details: **Vendor: Al Noor Supplies \| Amount: 15,000.00 SAR \| Submitted:** (today).

![The Respond panel shows the expression result](images/lab3a-24.png)

*Figure 24. The Respond panel shows the expression result*

7.  In **Choose your response**, select **Approve**. Add a comment if you like. Select **Confirm**.

8.  Go back to the flow. Wait 20 seconds and select **Refresh**.

    **✓ You should see:** Status **Succeeded**. Open the run to see every step with a green tick.

![The completed run](images/lab3a-25.png)

*Figure 25. The completed run*

9.  Open invoice INV-1001 again.

    **✓ You should see: Approval Status: Approved**.

![The flow wrote Approved back to the invoice](images/lab3a-26.png)

*Figure 26. The flow wrote Approved back to the invoice*

> 📝 **If nothing arrives in Approvals**
>
> The first approval in a new environment can take one or two minutes. Refresh the page. Do not create a second invoice yet.
>
> The run stays **Running** until someone responds. That is normal.

### Try it yourself

- Create invoice **INV-1002** for **5,000**. The condition is false, so no approval is sent and the run ends quickly.

- Create invoice **INV-1003** for **20,000** and select **Reject**. The status becomes **Rejected**.

# Part 6 — Error handling: Try and Catch

**■ Portal-verified — built and run in Phase 2 Lab on 28 Nov 2026**

A scope is a box that groups actions. If anything inside the **Try** scope fails, the **Catch** scope runs. You will make a step fail on purpose and watch Catch handle it.

## 6.1 Create the flow

1.  In your solution, select **New** \> **Automation** \> **Cloud flow** \> **Instant**.

2.  Set **Flow name** to INV - Error Handling Demo.

3.  Select **Manually trigger a flow**. Select **Create**.

![Build an instant cloud flow](images/lab3a-27.png)

*Figure 27. Build an instant cloud flow*

4.  If the classic designer opens: select **+ New step**, add a **Scope**, and select **Save**.

5.  Go to **make.powerautomate.com** \> **My flows** \> **INV - Error Handling Demo** \> **Edit**.

    **✓ You should see:** The new designer, with the **New designer** switch on at the top right.

## 6.2 Build the Try scope

1.  Select the **Scope** card. In the panel, change the title from Scope to Try.

2.  Close the panel. Select the small arrow on the Try card to expand it.

3.  Select the **+** inside Try. Search for Compose and select it (Data Operation).

4.  Change its title to Read invoice amount.

5.  Click **Inputs**. Select the **fx** button. Paste this expression and select **Add**:

```text
int('SAR 15,000')
```

- This fails on purpose. "SAR 15,000" is text, not a number. Real invoices often arrive like this.

- The editor may show "This expression has a problem". That is expected. The token still goes in.

![The step that will fail](images/lab3a-28.png)

*Figure 28. The step that will fail*

## 6.3 Build the Catch scope

1.  Close the panel. Select the **+** under the Try scope (outside it). Add another **Scope**.

2.  Change its title to Catch.

3.  In the Catch panel, select the **Settings** tab.

4.  Under **Run after**, expand **Try**.

5.  Tick **Has failed** and **Has timed out**. Untick **Is successful**.

![Catch runs only when Try fails or times out](images/lab3a-29.png)

*Figure 29. Catch runs only when Try fails or times out*

6.  Select **Save**.

    **✓ You should see: Your flow is ready to go. We recommend you test it.**

## 6.4 Run it

1.  Select **Back**. On the flow page, select **Run** \> **Run flow**.

2.  Select **All runs**, then open the newest run.

    **✓ You should see: Try** has a red mark and the message **ActionFailed**. **Catch** has a green tick. The run says **Your flow ran successfully**.

![Try failed, Catch ran, the run succeeded](images/lab3a-30.png)

*Figure 30. Try failed, Catch ran, the run succeeded*

> 📝 **Why does the run say Succeeded?**
>
> The failure was handled by Catch. Power Automate marks a run as failed only when a failure is not handled.
>
> If you want the run to show **Failed** for monitoring, add a **Terminate** action at the end of Catch with **Status: Failed**.

## 6.5 Log the error inside Catch

**■ Documented — written from Microsoft Learn; check the screen names before class**

1.  Select **Edit**. Select the **+** inside Catch. Add **Compose**. Title: Error details.

2.  In **Inputs**, select **fx**, paste this and select **Add**:

```text
result('Try')
```

- result() returns the status and error message of every action inside the Try scope.

3.  Save and run again. Open the run, then open **Error details**.

    **✓ You should see:** The **Outputs** show the failed action and the text of the error.

## 6.6 Retry policy

**■ Documented — written from Microsoft Learn; check the screen names before class**

Actions that call a service (for example **Update a row**) can retry by themselves when the service is busy. You set this on the action.

1.  Open **INV - Invoice Approval** with **Edit**.

2.  Select the **Update a row** action. Select the **Settings** tab.

3.  Find **Retry policy**. Change it from **Default** to **Exponential interval**.

4.  Set **Count** to 4 and **Interval** to PT10S (10 seconds).

5.  Select **Save**.

- **Default** already retries up to 4 times for errors such as 429 (too many requests) and 5xx.

- **None** turns retries off. Use it only when a retry could do something twice, such as sending a payment.

# Part 7 — AI and agents in flows

**■ Documented — written from Microsoft Learn; check the screen names before class**

## 7.1 Run a prompt in a flow

**Run a prompt** sends text to an AI Builder prompt and returns the answer. The action is listed under **AI capabilities** when you add an action (portal-checked on 28 Nov 2026).

1.  Go to **make.powerautomate.com** \> **AI hub** \> **Prompts** \> **Build your own prompt**.

2.  Name it Invoice spend category.

3.  Write the instruction:

```text
Read this invoice description and return one word only:
IT, Facilities, Travel, Services or Other.
Description: [Description]
```

4.  Select **+ Add content** \> **Text** to make **Description** an input. Give it a sample value, for example Annual laptop support contract.

5.  Select **Test**. Check the answer is **IT**. Select **Save**.

6.  Open **INV - Invoice Approval** with **Edit**. Before the condition, add the action **Run a prompt**.

7.  Select **Invoice spend category**. Set **Description** to **Vendor Name** (or a description column if you add one).

8.  Use the prompt's **Text** output in the approval **Details**, for example "Category: …".

> 📝 **Credits**
>
> Prompts use AI Builder credits. Your lab licence includes capacity. Each test run uses a small amount.

## 7.2 Let a Copilot Studio agent call a flow

When you create an instant flow, the trigger **When an agent calls the flow** is in the list (portal-checked). An agent in Copilot Studio can use this flow as a tool.

1.  Create an instant flow. Choose **When an agent calls the flow**.

2.  Add an input named InvoiceNumber (Text).

3.  Add **List rows** (Dataverse). Set **Table name** to **Invoices**.

4.  In **Filter rows**, type inv_invoicenumber eq ' then add **InvoiceNumber** from Dynamic content, then type '.

5.  End with **Respond to the agent**. Return the **Approval Status**.

6.  In Copilot Studio, open your agent \> **Tools** \> **+ Add a tool** \> **Flow**, and select this flow.

7.  Ask the agent: "What is the status of invoice INV-1001?"

# Part 8 — Desktop flows (instructor demo only)

**■ Documented — written from Microsoft Learn; check the screen names before class**

Desktop flows (RPA) run on a Windows PC with Power Automate for desktop installed. The lab browser cannot run them, so your instructor shows this part.

- Demo idea: open a legacy finance app, type the invoice number, total and vendor, and press Save.

- A cloud flow calls the desktop flow with the action **Run a flow built with Power Automate for desktop**.

- Attended mode runs while a user is signed in. Your licence (Power Automate Premium) covers attended RPA.

- Unattended mode runs on a locked machine. It needs the **Power Automate Process** licence, which this lab does not have.

# Checklist

| **Check** | **Done** |
|----|----|
| Solution Invoice Automation Lab exists with publisher prefix inv | ☐ |
| Invoice table has the four columns and they show on the form | ☐ |
| INV - Invoice Approval runs, sends an approval and writes Approved | ☐ |
| A small invoice (under 10,000) skips the approval | ☐ |
| INV - Error Handling Demo shows Try failed and Catch ran | ☐ |
