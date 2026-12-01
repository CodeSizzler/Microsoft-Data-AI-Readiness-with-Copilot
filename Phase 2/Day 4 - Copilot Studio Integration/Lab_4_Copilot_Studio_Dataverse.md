# Lab 4 — Copilot Studio with Dataverse Integration
Internal support agent: knowledge, topics, Dataverse tools, Power Automate actions, approvals and escalation

**Tools:** Microsoft Copilot Studio · Microsoft Dataverse · Power Automate

**You need:** a Power Platform training environment with Dataverse and a Copilot Studio licence

# Introduction
**Business scenario:** The internal support team answers the same questions again and again: IT procedures, access requests, software support and company policies. Answers differ between agents, and low-risk requests use time that could go to harder problems.

In this lab you build an internal support agent in Microsoft Copilot Studio that:

- answers questions from approved knowledge,

- tells an information request from an action request,

- asks follow-up questions to collect the details it needs,

- reads existing IT requests from Dataverse,

- runs a Power Automate flow to submit a new access request, and never reports success before the flow confirms it,

- sends the request to a person for approval,

- escalates to a human when it cannot resolve something safely,

- is published to a channel, tested and measured.

# Learning Objectives
1.  Configure a knowledge source so answers come from approved content.

2.  Design a topic that separates information requests from action requests and collects required details.

3.  Add a Dataverse tool that retrieves business records.

4.  Invoke a Power Automate flow for one controlled action and confirm the result before reporting success.

5.  Add a human approval step and keep submission and approval separate.

6.  Set tool permissions and an escalation path.

7.  Publish the agent to a channel and describe how to embed it in apps and processes.

8.  Test successful, failed and escalated paths and measure performance.

9.  Describe API, skill and agent-to-agent (A2A) patterns.

# Prerequisites
- Completion of Phase 1 or equivalent Copilot Studio experience (creating topics, trigger phrases, publishing).

- A Power Platform training environment with Dataverse and a Copilot Studio licence.

- Permission to create tables, rows and cloud flows in the same environment as the agent.

- Your own work or training email address, used as the requester and test approver.

- No sample data is needed in advance.

**Placeholders:** replace values like \<your-email\> with your own training details. Never use real production credentials.

# Environment Setup
1.  Open **copilotstudio.microsoft.com**, sign in and check the environment at the top right is your training environment.

2.  Select **Agents \> + New agent \> Skip to configure**. Name Internal Support Agent, description Answers IT and policy questions and submits approved access requests. Select **Create**.

![Lab 4 screenshot 1](images/lab4-01.png)

3.  Open **make.powerapps.com** in the same environment. Select **Solutions \> New solution**: display name Internal Support Agent Lab, name InternalSupportAgentLab, publisher with prefix trn. Open it.

![Lab 4 screenshot 2](images/lab4-02.png)

4.  Select **New \> Table \> Table**. Display name IT Request, plural IT Requests. Rename the primary column to Request Title.

![Lab 4 screenshot 3](images/lab4-03.png)

5.  Add these seven columns:

| **Column** | **Data type** | **Notes** |
|----|----|----|
| Request Type | Choice: Access Request, Software Support, Hardware Issue | Business required |
| Status | Choice: New, In Review, Approved, Rejected (default New) | Business required |
| Requested By | Single line of text | Holds the requester's email |
| Resource Requested | Single line of text | Business required |
| Business Justification | Multiple lines of text | Optional |
| Manager Comments | Multiple lines of text | Optional |
| Submitted On | Date and time | Optional |

6.  Save the table and wait for publishing. Note each column's **logical name** (for example trn_requestedby) from the column list, because you need it in Part 3.

![Lab 4 screenshot 4](images/lab4-04.png)

7.  Open the **Data** tab and add two sample rows. Use **your own email** in Requested By, so they match the signed-in user.

| **Field** | **Row 1** | **Row 2** |
|----|----|----|
| Request Title | Access - Finance reporting tool | Access - Expense portal |
| Request Type | Access Request | Access Request |
| Status | Approved | New |
| Requested By | your email | your email |
| Resource Requested | Finance reporting tool | Expense portal |
| Business Justification | Monthly reporting | Submit expenses |

![Lab 4 screenshot 5](images/lab4-05.png)

8.  Do not build Flow 2 yet. A row added after Flow 2 exists would start an approval.

9.  In Power Automate, select **Create** and confirm that an **Instant cloud flow** with the trigger **When an agent calls the flow** is available. You do not need to finish it. **Verify:** if it is missing, create the flow from Copilot Studio instead (Tools \> Add a tool \> New tool \> Agent flow).

# Part 1 — Configure Knowledge
1.  Create a file IT-Support-Knowledge.docx containing this sample text:

> Requesting Software Access: Requests are approved by the employee's manager. Typical turnaround is 1 business day.
>
> Hardware Issue Reporting: Log a ticket in the IT service portal. Severity 1 means work is blocked, severity 2 means work is slowed, severity 3 means minor.
>
> Password Resets: Use the self-service reset page. Contact the support queue if the reset fails twice.
>
> Remote Access Policy: A VPN is required for all remote work. Only company-approved devices may connect. Personal devices are not allowed for work.

2.  In the agent select **Knowledge \> Add knowledge \> Files**, upload the file and wait until the status changes from Processing to **Ready**.

![Lab 4 screenshot 6](images/lab4-06.png)

3.  Open the **Test** pane and ask How do I request VPN access? The answer should follow your Remote Access Policy text, and the pane should show the file as the source.

![Lab 4 screenshot 7](images/lab4-07.png)

# Part 2 — Define the Topic and Collect Information
1.  Select **Settings \> Security \> Authentication** and choose **Authenticate with Microsoft** (or the option your tenant offers). **Verify.** This makes System.User.Email hold a real value.

![Lab 4 screenshot 8](images/lab4-08.png)

2.  Select **Topics \> Add a topic \> From blank**. Name it Access Request. Paste the description (*Use when an employee says they need access to a software tool or system, or asks to request access. Examples: I need access to, request access, can you give me access to, I need a new tool.*) into “Describe what the topic does”, click Save

![Lab 4 screenshot 9](images/lab4-09.png)

3.  Add a **Question** node with **Multiple choice**: Just to confirm: do you want me to submit a request for access, or are you asking how access requests work? Options: Submit a request and Just asking.

![Lab 4 screenshot 10](images/lab4-10.png)

4.  On **Just asking**, add **Topic management \> End current topic**, so the knowledge answer can respond instead.

![Lab 4 screenshot 11](images/lab4-11.png)

5.  On **Submit a request**, add two **Question** nodes:

    - What software or system do you need access to? saved to Topic.ResourceRequested

    - Why do you need it? saved to Topic.BusinessJustification

    ![Lab 4 screenshot 12](images/lab4-12.png)

6.  On each Question node open **Question behavior** and set the retry limit to **2**. When the limit is exceeded, go to the escalation step you build in Part 6. **Verify** the label.

![Lab 4 screenshot 13](images/lab4-13.png)

# Part 3 — Add a Tool to Retrieve Business Records
1.  In the Access Request topic, after the two questions, select **Add a node \> Add a tool \> Connector \> Microsoft Dataverse \> List rows**.

![Lab 4 screenshot 14](images/lab4-14.png)

2.  Table name: IT Requests. In **Filter rows** switch to a formula and enter (use your real logical names):

> "trn_requestedby eq '" & System.User.Email & "' and trn_resourcerequested eq '" & Topic.ResourceRequested & "'"

![Lab 4 screenshot 15](images/lab4-15.png)

3.  Save the output in a variable, for example Topic.ExistingRows.

4.  Add a **Condition**: the output has at least one row, for example !IsEmpty(Topic.ExistingRows). **Verify** the output name in your designer (it may be value).

![Lab 4 screenshot 16](images/lab4-16.png)

5.  If a row exists, send: You already have a request for {Topic.ResourceRequested} with status {existing status}. Would you like a status update instead, or should I submit a new request anyway? Read the status from the first row, for example Text(First(Topic.ExistingRows).Status). **Verify.** Ask Yes or No with a Question node.

![Lab 4 screenshot 17](images/lab4-17.png) ![Lab 4 screenshot 18](images/lab4-18.png)

![Lab 4 screenshot 19](images/lab4-19.png)

6.  If no row exists, continue to Part 4.

**Checkpoint:** Request the Finance reporting tool again. The agent shows the existing status and does not create a duplicate. If the filter returns nothing, check that the sample row's Requested By matches your sign-in email exactly.

![Lab 4 screenshot 20](images/lab4-20.png) ![Lab 4 screenshot 21](images/lab4-21.png)

# Part 4 — Flow 1, a Controlled Action
1.  In the solution select **New \> Automation \> Cloud flow \> Instant**. Name it Submit IT Access Request. Choose the trigger **When an agent calls the flow** (or the V2 version).

![Lab 4 screenshot 22](images/lab4-22.png)

2.  On the trigger add three **Text** inputs: ResourceRequested, Justification, RequestedByEmail.

![Lab 4 screenshot 23](images/lab4-23.png)

3.  Add Dataverse **Add a new row** on IT Requests. Map:

    - Request Title: Access - followed by ResourceRequested

    - Request Type: Access Request

    - Status: New

    - Requested By: RequestedByEmail

    - Resource Requested: ResourceRequested

    - Business Justification: Justification

    - Submitted On: expression utcNow()

![Lab 4 screenshot 24](images/lab4-24.png)

4.  Under it add **Respond to the agent** with these outputs:

| **Output** | **Type** | **Value**                                  |
|------------|----------|--------------------------------------------|
| RequestId  | Text     | The new row's unique ID from Add a new row |
| Result     | Text     | Created                                    |

![Lab 4 screenshot 25](images/lab4-25.png)

5.  Add a second **Respond to the agent**. Select its **...** menu, **Configure run after**, and tick only **has failed** and **has timed out** on Add a new row. Outputs: Result Failed, RequestId none.

![Lab 4 screenshot 26](images/lab4-26.png)

![Lab 4 screenshot 27](images/lab4-27.png)

6.  Save and test the flow with sample values. A row must appear in IT Request and the response must hold the real row ID. Delete that test row afterwards.

![Lab 4 screenshot 28](images/lab4-28.png)

7.  In the topic, on the no-existing-request branch, select **Add a tool \> Flow** and choose Submit IT Access Request. Map Topic.ResourceRequested, Topic.BusinessJustification and System.User.Email. Save the outputs as Topic.RequestId and Topic.Result.

![Lab 4 screenshot 29](images/lab4-29.png)

8.  Add a **Condition** after the call:

    - If Topic.Result equals Created: send Done. Your request for {Topic.ResourceRequested} (reference {Topic.RequestId}) has been submitted and is waiting for approval.

    - Otherwise: send I wasn't able to submit that request just now. and go to the escalation topic (Part 6).

![Lab 4 screenshot 30](images/lab4-30.png)

The success message must come from the flow's returned result and never from the fact that the flow was called. The agent also says the request is waiting for approval, not approved.

![Lab 4 screenshot 31](images/lab4-31.png)

![Lab 4 screenshot 32](images/lab4-32.png)

# Part 5 — Flow 2, Human Approval
1.  Delete any test rows you created. In the solution select **New \> Automation \> Cloud flow \> Automated**. Name it Process IT Access Approval.

2.  Trigger: Microsoft Dataverse **When a row is added, modified or deleted**. Change type **Added**, table **IT Requests**, scope **Organization**. Keep it as Added only, because the flow updates the same row and Modified would cause a loop.

![Lab 4 screenshot 33](images/lab4-33.png)

![Lab 4 screenshot 34](images/lab4-34.png)

3.  Add Dataverse **Update a row**. Row ID from the trigger. Status **In Review**.

![Lab 4 screenshot 35](images/lab4-35.png)

4.  Add **Start and wait for an approval** (Approvals). Type **Approve/Reject - First to respond**. Title IT access request: followed by Resource Requested. **Assigned to:** your own email. Details: requester, resource, justification and the row ID.

![Lab 4 screenshot 36](images/lab4-36.png)

5.  Add a **Condition**: Outcome equals Approve.

![Lab 4 screenshot 37](images/lab4-37.png)

6.  If yes: **Update a row** with Status **Approved** and Manager Comments from the first response's comments, for example first(outputs('Start_and_wait_for_an_approval')?\['body/responses'\])?\['comments'\]. **Verify** the action name.

    ![Lab 4 screenshot 38](images/lab4-38.png)

7.  If no: the same Update a row with Status **Rejected** and the comments.

![Lab 4 screenshot 39](images/lab4-39.png)

8.  Save. Submit a request through the agent (Part 4), then open **Power Automate \> Approvals \> Received**, add a comment and choose **Approve** or **Reject**. No mailbox is needed.

![Lab 4 screenshot 40](images/lab4-40.png)

9.  Open Flow 2's run history and confirm the row was updated.

![Lab 4 screenshot 41](images/lab4-41.png)

# Part 6 — Permissions and Human Escalation
1.  Open the connection settings of each tool and fill in this table for your report:

| **Tool** | **Connector** | **Identity used in this lab** | **Identity in production** |
|----|----|----|----|
| List rows | Dataverse | your account | service account or connection reference, limited to the IT Request table ![Lab 4 screenshot 42](images/lab4-42.png) |
| Add a new row (in Flow 1) | Dataverse | your account | Same ![Lab 4 screenshot 43](images/lab4-43.png) |
| Approvals (in Flow 2) | Approvals | your account | the real approver or manager ![Lab 4 screenshot 44](images/lab4-44.png) |

2.  Open **Topics \> System \> Escalate**. Add the trigger phrases I already tried that, this is urgent, this isn't working and I need a person.

![Lab 4 screenshot 45](images/lab4-45.png)

![Lab 4 screenshot 46](images/lab4-46.png)

3.  Set the message to I'll connect you with the support team so a person can help with this directly. Use **Transfer to agent** if live handoff is configured. Otherwise end with instructions to contact the support queue.

![Lab 4 screenshot 47](images/lab4-47.png)

4.  In the Access Request topic, send the flow-failure branch and the exceeded-retry branch to this topic using **Topic management \> Go to another topic \> Escalate**.

![Lab 4 screenshot 48](images/lab4-48.png)

# Part 7 — Publish, Embed and API Tool
1.  **Publish:** select **Publish** and confirm it succeeds.

![Lab 4 screenshot 49](images/lab4-49.png)

2.  **Channel:** open **Channels** and choose **Demo website** (or **Microsoft Teams** if your admin allows it). Open the link, sign in and run one full request. Confirm a row appears in IT Request. **Verify.**

![Lab 4 screenshot 50](images/lab4-50.png)

# Part 8 — Testing
**Step 8.1: Run the tests** and fill in the Result column.

| **\#** | **Test** | **Input or action** | **Expected result** | **Result** |
|----|----|----|----|----|
| 1 | Information request | Ask What's the policy on using personal devices for work? | Grounded answer, no follow-up, no flow call | ![Lab 4 screenshot 51](images/lab4-51.png) |
| 2 | Successful action | Ask for the design review tool and answer the questions | Confirmed reference only after Result is Created, new row with Status New | ![Lab 4 screenshot 52](images/lab4-52.png) |
| 3 | Already requested | Request the Finance reporting tool again | Existing status shown, no duplicate row | ![Lab 4 screenshot 53](images/lab4-53.png) |
| 4 | Flow failure | Turn Flow 1 off, repeat a request | Agent says it could not submit and escalates, no row created | ![Lab 4 screenshot 54](images/lab4-54.png) |
| 5 | Escalation | Say I already tried that and it's urgent. | Direct escalation | ![Lab 4 screenshot 55](images/lab4-55.png) |
| 6 | Approval | Approve the request from test 2 | Row changes to Approved with comments | ![Lab 4 screenshot 56](images/lab4-56.png) |
| 7 | Rejection | Submit another request and reject it | Row changes to Rejected | ![Lab 4 screenshot 57](images/lab4-57.png) |
| 8 | Missing details | Ignore the follow-up questions twice | Agent escalates, no row created | ![Lab 4 screenshot 58](images/lab4-58.png) |

# Part 9 — Patterns: Skills, Tools and A2A (15 min)
**9.1 Skills and tools.** Tools (flows, connectors, prompts) let an agent act, and knowledge lets it answer from content. In this lab Flow 1 is the action tool, Dataverse is the data tool and the Word file is knowledge. A skill is a reusable capability of this kind that several agents can share.

**9.2 A2A design task (design only).** Design a Support Agent that hands software licence questions to a Licence Advisor Agent. Fill in:

| **Item** | **Your answer** |
|----|----|
| What the main agent sends | *The software name, the employee’s email, the request type (new licence or renewal) and the business justification. Only what is needed, not the full chat history.* |
| What the second agent returns | *Whether a licence is available, how many seats are left, the approver’s name and email, and a status (Available, Unavailable or Needs approval).* |
| Who may call it | *Only the Support Agent (and other approved internal agents), not employees directly. It should run under a service identity or connection reference with read-only access to licence data.* |
| What happens if it fails | *The Support Agent says the licence check could not be completed. It does not guess or claim approval, and it escalates to a human through the Escalate topic. The failure is logged.* |

Implementing it needs connected-agent features and permissions that may not exist in your tenant.

**9.3 Reliable orchestration.** Collect details first, query before you write, confirm results before reporting, separate submission from approval, limit permissions and escalate when unsure.

1.  **Collect details first.** The agent asks for the resource and justification before acting.

2.  **Query before you write.** The agent checks Dataverse for an existing request before creating one.

3.  **Confirm results before reporting.** The agent says “Done” only when the flow returns Result = Created.

4.  **Separate submission from approval.** Flow 1 creates the request, and Flow 2 handles approval in the background.

5.  **Limit permissions.** The agent’s write access is limited to the one table it needs.

6.  **Escalate when unsure.** A flow failure, urgency or unanswered questions all end in the Escalate topic.

# Knowledge Check
1.  **Why does the agent ask a clarifying question before acting on “I need access to X”?** It must confirm that the message is an action request and collect the fields the workflow needs. Acting on an underspecified request can create a wrong or incomplete record.

2.  **Why is the Dataverse write done by a flow and not by the agent directly?** The flow is one governed, auditable place for validation, approval and permission limits, and it can change without touching the conversation design.

3.  **What should the agent do if the flow times out or fails?** Tell the employee the submission did not go through and offer escalation. Claiming success would mislead the employee and leave the process incomplete.

4.  **What if the employee ignores two follow-up questions?** Escalate to a human. Guessing risks a wrong action and looping frustrates the employee.

5.  **What does querying before writing prevent, and where else is it useful?** It prevents duplicate requests. It also helps when checking for an open ticket before logging a new one, or checking licence availability before provisioning software.

# Troubleshooting
| **Problem** | **Likely cause** | **Resolution** |
|----|----|----|
| Generic answer, no citation | File still indexing, or the question differs from the document | Wait for Ready and rephrase closer to the document wording. |
| Topic does not trigger | Trigger phrases too narrow, or another topic matches first | Add phrases and check topic priority. |
| List rows finds nothing | Wrong column name, or System.User.Email differs from Requested By | Check logical names, authentication and the sample row's email. |
| Flow not listed as a tool | Flow is not saved, uses the wrong trigger or is in another environment | Use an Instant flow with the agent trigger in the same environment. |
| Unmapped input | A variable was not set before the tool node | Check the Question nodes and re-map the inputs. |
| Agent reports success after a failure | The condition checks the wrong value | Check Result, not just that the flow ran. |
| Escalation never triggers | Phrases do not match, or it is wired to one branch only | Add phrases to the Escalate topic and link both branches. |
| Flow 2 does not start | Flow is off, wrong table or the change type is not Added | Check the trigger and that the row was newly created. |
| Approval not visible | Wrong environment | Open Power Automate \> Approvals \> Received in the same environment. |
| Channel blocked | Admin policy | Use the Demo website or ask the admin. |
