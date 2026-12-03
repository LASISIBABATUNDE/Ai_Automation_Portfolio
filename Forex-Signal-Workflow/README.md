# Forex Signal Workflow: Currency Pair Analysis (n8n)

> **Demo project:** built for learning purposes only. Nothing here is financial advice.

An n8n workflow that takes a currency pair from a Telegram message, retrieves market data through API requests, analyses it with an AI agent and replies with a plain-text trade summary.

![Forex signal workflow](workflow.png)

---

## What It Does

1. **Telegram Trigger** receives a message containing the currency pair, for example USD/JPY.
2. **HTTP Request nodes** retrieve the market data through API calls:
   - technical analysis on the **1-hour** and **4-hour** timeframes
   - financial data covering **1-day** and **7-days** periods
3. **Code in JavaScript** cleans and restructures the incoming JSON so the AI agent can read it easily.
4. **AI Agent** (Google Gemini chat model) reads the analysis, covering the timeframe bias, trade idea, key notes and data warnings, and turns it into a clear trade summary.
5. **Telegram** sends the result back as plain, readable text.

## Tech Stack

- **n8n** for workflow automation
- **Telegram** as the user interface
- **HTTP Request node** to retrieve data from market APIs
- **JavaScript (Code node)** for data cleaning
- **Google Gemini** as the AI model

## Key Features

- Works from a simple Telegram message
- Combines short-term (1h, 4h) and longer-term (1-day,7-days) data in one analysis
- Data cleaning step that makes API output easier for the AI to process
- Data warnings that flag missing or unreliable inputs
- Plain-text output that reads well on mobile
