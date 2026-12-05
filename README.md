# Contract Approval Tracker

A small Power Automate Desktop + Power BI prototype that records contract review decisions and summarizes them in a report. Built as a hands-on exercise in approval workflows, input validation and reporting, using fictional data only.

```mermaid
flowchart LR
    A["Contract title"] --> B{"Approve?"}
    B -->|"Yes = Approved<br/>No = Rejected"| C["Reviewer"]
    C --> D["Comment"]
    D -->|"+ timestamp"| E[("approval_log.txt")]
    E -.->|Refresh| F["Power BI report"]
```

## What it does

- **Records a decision:** contract title, Approved or Rejected, reviewer, comment and timestamp.
- **Validates input:** Enter the reviewer's name and a comment. The flow reopens the corresponding dialog when a required field is empty. A comment containing `|` also triggers the validation message, with the original text available for editing.
- **Logs decisions:** The flow finds the current user's **Documents** folder and appends one line to `approval_log.txt`. **Cancel** at any dialog ends the run without adding a record.
- **Reports on it:** a Power BI report with total, approved and rejected counts and a table of all decisions.

## Try it

1. On Windows, create a flow in Power Automate Desktop in **Sequence** mode with **Power Fx** disabled.
2. Copy the actions from `power-automate/contract-approval-tracker.pad.txt` and paste them into the flow designer. ([How to share desktop flows](https://learn.microsoft.com/en-us/power-automate/desktop-flows/how-to/share-export-desktop-flows).) If a separate subflow is created, make sure **Main** runs those actions.
3. Run it with fictional data and without `|` in any field.

| Demo input | Result |
| --- | --- |
| **Yes** for `Demo NDA`, reviewer `Demo Reviewer`, comment `Ready for signature.` | One line with `Approved` |
| **No** for `Demo Supplier Agreement`, comment `Please add a termination clause.` | One line with `Rejected` |
| A comment with `\|` | The dialog reopens so the text can be corrected |
| **Cancel** in any dialog | The run ends, nothing is written |

Each decision is appended to `approval_log.txt` in the user's **Documents** folder. A sample is in [`examples/approval_log.txt`](examples/approval_log.txt).

<details>
<summary><strong>Connect Power BI Desktop</strong></summary>

1. **Home → Get data → Text/CSV**, select `approval_log.txt` (or the sample log).
2. Set the delimiter to `|` and select **Transform Data**. The first line is a decision record, so keep it as data. If accented characters look wrong, set **File Origin** to match the source encoding. The flow writes in **Unicode**.
3. Name the columns `Decision Timestamp`, `Contract Title`, `Decision Status`, `Reviewer`, `Comment`, trim whitespace, set the timestamp to **Date/Time** and select **Close & Apply**.
4. Add cards for **Total Decisions**, **Approved** and **Rejected**, plus a table with all five fields.
5. Record a new rejection in the flow, then **Home → Refresh**. The **Rejected** card goes up by one and the new comment appears in the table.

</details>

## Limits and next steps

This is a prototype: fictional data, reviewer names typed in manually and a local text log. It is not a contract lifecycle management (CLM) system.

For a production version I would:
- use a cloud flow with a real approval step and notifications;
- store records in a central, access-controlled location instead of a local file;
- capture contract metadata (counterparty, type, expiry date) and send reminders before renewals.

## Dashboard Preview

The generated `approval_log.txt` serves as the data source for the Power BI report, providing real-time visibility into contract bottlenecks and approval rates:

![Power BI Approval Dashboard](docs/images/power-bi-dashboard.png)
