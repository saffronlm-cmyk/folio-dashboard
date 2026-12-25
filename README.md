# Folio Dashboard

A personal finance dashboard that reads transactions from a Google Sheet after sign-in, with budgeting, savings and net-worth tracking, and a UK income estimator. It is a single `index.html` with no build step. Signed-out visitors see sample data.

## Run locally

```bash
./start.command
```

This serves the app at `http://localhost:9000/index.html`. Use port 9000, because Google sign-in is registered for it.

## Privacy

No bank transactions or payslips belong in this repo. Transactions are read at runtime using the owner's Google sign-in. The Google client ID, spreadsheet ID and Supabase publishable key in the code are identifiers, not passwords.

## Built with

HTML, CSS and JavaScript, Chart.js, Google Identity Services, the Google Sheets API (read-only) and Supabase for syncing devices.
