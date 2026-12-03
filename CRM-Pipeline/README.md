# CRM Pipeline: Lead Capture, Qualification and Payment (n8n)

> **Demo project:** built as a practice project to demonstrate CRM and lead management automation.

A three-stage CRM automation built in **n8n**. It follows a person through the customer journey, from first enquiry to paying client, using Tally forms, Google Sheets and Gmail.

![CRM pipeline workflow](workflow.png)

---

## The Problem

Businesses lose leads when enquiries are tracked by hand. Records go out of date, follow-up emails are late, and nobody can tell whether a person is a new lead, a serious prospect or a paying client.

## The Solution

One Google Sheet acts as the single source of truth and is updated automatically at every stage. Each stage sends the right email without anyone having to remember to.

---

## How It Works

The workflow has three pipelines, each started by its own Tally form.

| Stage | Trigger | What it does |
|---|---|---|
| **1. Lead capture** | Tally form | Collects the lead's data, adds it as a new row in Google Sheets and sends an email through Gmail |
| **2. Lead qualification** | Tally form | Finds the lead's row, updates it to qualify the lead as a probable client and sends an email through Gmail |
| **3. Payment pipeline** | Tally form | For clients who have already made a purchase. An **If** node routes each submission, the record is updated in Google Sheets and the matching email is sent through Gmail |

### Nodes Used

- **Tally Trigger** starts each pipeline when a form is submitted
- **Google Sheets** (Append row, Get row(s), Update row) stores, finds and updates records
- **If** applies conditional logic to route data
- **Gmail** (Send a message) sends automatic emails at each stage

---

## Tech Stack

- **n8n** for workflow automation
- **Tally** for form-based data capture
- **Google Sheets** as the lead and client database
- **Gmail** for automated email communication

## Key Features

- Complete lead-to-client journey in one workflow
- Automatic record creation and updates, with no manual data entry
- Conditional routing with an If node
- Automated email follow-up at every stage

