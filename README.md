# Lead to HubSpot (Practice Project)

An n8n workflow that takes new leads from a Google Sheet, adds them to HubSpot, sends a welcome email, and marks each row as done.

> **Note:** This is a practice project I built to learn n8n. It is not client work.

## What it does
1. Reads lead rows from Google Sheets
2. Keeps only new leads (status is not `done`)
3. Creates or updates the contact in HubSpot (no duplicates)
4. Sends a welcome email through Gmail
5. Marks the row as `done` in the sheet

Running it a second time processes 0 leads, so nobody gets emailed twice.

## Google Sheet columns
| name | email | status |
|------|-------|--------|

Leave `status` empty for new leads. The workflow writes `done` after processing.

## Setup
1. Import `lead-to-hubspot.json` into n8n
2. Connect your own Google Sheets, HubSpot, and Gmail credentials
3. In the Google Sheets nodes, select your own spreadsheet and tab (replace `YOUR_GOOGLE_SHEET_ID` and `YOUR_SHEET_TAB_ID`)
4. In the Gmail node, replace `your-email@example.com`
5. Click Execute workflow

## Tools
n8n, Google Sheets, HubSpot, Gmail

## Reliability (added Dec 8)

- Before calling HubSpot, the row is marked `pending`.
- If HubSpot fails, the row stays `pending` and I get a Gmail alert with the lead email and the error.
- On the next run, `pending` rows are tried again. When HubSpot works, the row becomes `done`.
- Rows marked `done` are skipped, so there are no duplicate contacts or emails.

**Tested:** a bad email (`not-an-email`) gave a HubSpot error, an alert email arrived, and the row stayed `pending`. After I fixed the email, the retry worked and the row became `done`.
"Error Alert workflow: sends an email if any node crashes. Tested with a deliberate crash."

## Safety notes (practice project)
- Run one execution at a time. Two runs at the same time are not prevented.
- Never re-send an uncertain email without checking Gmail Sent first.
- The Error Alert works only for automatic runs, not manual runs.

  ## Stuck Row Alert: limits
- It runs once a day at 9am New York time (7pm Pakistan time).
- A stuck row can wait about 24 hours before the alert.
- If the computer or n8n is off, the alert does not run.
- Nobody else checks when I am away.

## Max attempts (practice project)
- Each time a lead is tried, the `attempts` column goes up by 1.
- A lead with 3 attempts is skipped by the main workflow.
- The Stuck Row Alert workflow emails me about any row that has 3 or more attempts and is not done.
- Tested with a fake bad email: 3 failures, then the 4th run skipped it.
- Not tested yet: the new wording of the failure email.

## Author
Muskan, Lahore. n8n automation, available for small paid projects.
