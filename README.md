# FileSure — Company Story

A responsive, single-page financial storytelling dashboard built with vanilla HTML, CSS and JavaScript. It reads `filings.json` at runtime and normalizes financial amounts before rendering the chart, KPIs and year-by-year view.

## Run locally

From this directory, start a local web server:

```bash
python -m http.server 8000
```
AI- Chat : https://claude.ai/chat/8b216a1c-913a-3a48-91e4-b6a1930bae2a
Then open <http://localhost:8000>.

You can also use `npx serve .`. No build step, backend, package install or JavaScript framework is required.

## Features

- Responsive sticky navigation and mobile menu.
- Revenue chart with a missing-year marker, latest-year highlight, range selector and selectable years.
- Revenue, profit and profitability KPI cards with trend lines.
- Year-by-year financial timeline with filing date, original unit, profit/loss, events and warnings.
- Data insights for duplicate records, revised accounts, mixed units, missing years, unusual revenue and loan chronology.
- Growth-story playback.
- Print-ready financial report. Choose **Save as PDF** in the browser print dialog.

## Data handling

- Source values are read from `filings.json`; financial values are not hardcoded into the dashboard.
- Rupees, lakhs and crores are normalized to INR before comparison.
- Duplicate filing records are deduplicated for calculations and disclosed in Data Insights.
- When multiple Accounts filings exist for a financial year, the latest filing date is used; earlier values remain visible in the revision finding.
- Missing financial years remain empty and are never interpolated.
- Unusual revenue values are shown as filed and flagged for verification.
- Loan registration and repayment events retain their original filing dates, even when the chronology appears inconsistent.

## Important dataset note

The supplied JSON explicitly states that the company and every figure are fictional sample data. This is shown in the dashboard and report footer.
