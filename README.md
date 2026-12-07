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

## Author
Muskan, Lahore. n8n automation, available for small paid projects.
