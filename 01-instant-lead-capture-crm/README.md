# 01 — Instant Lead Capture & CRM System

An end-to-end automated lead intake pipeline built with **n8n** that eliminates manual data entry and cuts lead response times from hours to under 5 seconds.

![Workflow Architecture](./workflow-preview.png)

## The Business Problem
Service businesses and agencies lose high-intent prospects when website inquiries sit unanswered in an inbox or require manual copy-pasting into spreadsheets. Delayed follow-ups drastically lower conversion rates.

## How It Works
1. **Lead Intake (n8n Form Trigger):** Captures prospect Name, Email, Project Budget, and Inquiry Details via a hosted web form.
2. **CRM Logging (Google Sheets):** Automatically appends or updates the lead record in a structured CRM spreadsheet.
3. **Instant Follow-Up (Gmail):** Sends a personalized confirmation email referencing the prospect's name and budget tier immediately upon submission.
4. **Real-Time Sales Alert (Telegram Bot API):** Pushes a formatted lead summary directly to the business owner's phone so high-budget leads can be claimed instantly.

## Tech Stack
* **Orchestration:** n8n (Self-Hosted)
* **Database / CRM:** Google Sheets API (OAuth 2.0)
* **Email Delivery:** Gmail API (OAuth 2.0)
* **Notifications:** Telegram Bot API

## Setup & Usage
1. Download `workflow.json` from this folder.
2. In your n8n instance, create a new workflow and select **Import from File**.
3. Connect your own **Google Sheets**, **Gmail**, and **Telegram Bot** credentials.
4. Replace the placeholder `Chat ID` in the Telegram node and paste your Google Sheet URL in the Sheets node.
5. Activate the workflow and share the Form Trigger production URL.
