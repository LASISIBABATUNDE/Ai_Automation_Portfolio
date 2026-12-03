# Automated Financial Audit Workflow

> Practice project: a demonstration build using sample data, not a live client system.

A Telegram bot that takes a finance spreadsheet (XLSX or CSV), audits it, and sends back a short summary in chat plus a detailed PDF audit report.

![Workflow](workflow.png)

## What it does

1. A user sends an XLSX or CSV file to the Telegram bot.
2. The workflow detects the file type and reads the data. For XLSX it loops through every sheet.
3. A JavaScript findings engine audits the data and builds one list of findings.
4. An AI agent writes the executive summary, recommendations and conclusion from that list.
5. The bot replies with a summary message, then sends the full report as a PDF.

## Design principle

JavaScript finds the discrepancies and calculates every figure. The AI only writes the plain-language text around them. The Telegram message and the PDF are both built from the same findings list, so they always agree, and the AI can't invent numbers.

## Checks performed

| Check | Type |
|---|---|
| Spending over monthly budget, by category and month | Potential risk |
| Reversed or negative transactions | Confirmed error |
| Pending transactions | Potential risk |
| Missing required fields | Confirmed error |
| Duplicate transaction IDs and references | Confirmed error |

Each finding is rated High, Medium or Low. Budget checks run only when the file includes a budgets sheet, so they apply to XLSX files and not to CSV files.

## Output

- **Telegram:** organisation, reporting period, executive summary, key metrics, findings by severity, high-severity items and recommendations.
- **PDF:** cover, executive summary, financial overview, detailed findings grouped by severity, data quality, recommendations and conclusion.

## Tools used

n8n, Telegram Bot API, OpenAI, PDF.co, JavaScript (Code nodes)

## Sample run

Tested on a sample workbook of 180 transactions and 60 budget lines (Jan to Jun 2026, demo company). The audit produced 26 findings.
