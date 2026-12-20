# AI Lead Qualification & CRM Automation using n8n

An AI-powered lead qualification and CRM automation workflow built with n8n, HubSpot, and Google Gemini.

## Workflow Overview

![Workflow screenshot](workflow.png)

## What it does

- Captures leads through a form submission
- Checks for existing contacts in HubSpot
- Analyzes and scores leads using AI (Google Gemini)
- Creates or updates the contact in HubSpot CRM
- Sends a personalized follow-up email through Gmail
- Records lead details in Google Sheets
- Sends an instant Slack notification for hot leads
- Includes a separate error-alert workflow to monitor failures

## Tools Used

n8n, HubSpot, Google Gemini, Gmail, Google Sheets, Slack, JavaScript

## Workflow Files

- [Main workflow (JSON)](ai-lead-qualification-workflow.json)
- [Error-alert workflow (JSON)](error-alert-workflow.json)

## How to use

1. Open n8n and choose **Import from File**.
2. Select the JSON file from this repository.
3. Connect your own credentials for HubSpot, Gemini, Gmail, Google Sheets and Slack.
4. Update the Slack channel and Google Sheet to your own.
5. Activate the workflow and submit the form to test it.

## Author

Wania Adnan | [LinkedIn](https://www.linkedin.com/in/wania-adnan-a559832ba?utm_source=share_via&utm_content=profile&utm_medium=member_ios) | [GitHub](https://github.com/waniaadnan12)
