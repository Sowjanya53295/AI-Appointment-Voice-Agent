# AI-Powered Appointment Confirmation & Follow-up Voice Agent

An AI voice-agent prototype designed to handle appointment confirmation conversations and organize call outcomes using Retell AI, n8n, webhooks, and Google Sheets.

## Project Overview

This project demonstrates how AI voice agents and workflow automation can work together to simplify appointment follow-up operations.

The voice agent handles simulated customer conversations, while n8n processes webhook events and updates appointment tracking records in Google Sheets.

## Architecture

**Google Sheets → n8n → Retell AI Voice Agent (Browser Simulation) → Synthetic Webhook Event → n8n → Google Sheets Update**

## Key Features

- AI-powered appointment confirmation conversations.
- Rescheduling request handling.
- Cancellation request handling.
- Customer identity verification before sharing appointment details.
- Webhook-based call-result processing.
- Call ID and conversation summary extraction.
- Automated Google Sheets record updates.
- Human follow-up review for appointment changes.

## Technology Stack

| Technology | Purpose |
|---|---|
| Retell AI | Voice-agent creation and simulation |
| n8n | Workflow automation |
| Google Sheets | Appointment tracking |
| Webhooks | Event communication |
| REST APIs | API integration concepts |

## Workflows

### 1. Appointment Outbound Workflow
- Reads appointment records from Google Sheets.
- Filters records with Pending status.
- Contains a Retell outbound-call API request template.

**Note:** Actual outbound phone calling is not deployed. The HTTP request remains disconnected and requires authorized phone numbers and API configuration.

### 2. Call Results Webhook Workflow
- Receives POST webhook events.
- Filters `call_analyzed` events.
- Extracts call ID and call summary.
- Updates the matching Google Sheets record.
- Marks the result for human review.

## Testing

The following scenarios were successfully tested through browser-based simulation:

- Appointment confirmation.
- Rescheduling request.
- Cancellation request.

The n8n webhook-to-Google-Sheets workflow was tested using a synthetic webhook payload.

**This project does not claim a verified live Retell-to-n8n webhook integration or real outbound phone calls.**

## Future Improvements

- Secure production webhook authentication.
- Verify actual Retell webhook payloads.
- Use unique appointment identifiers for reliable record matching.
- Add production-ready outbound calling with authorized phone numbers.
- Add human-in-the-loop notification workflows.

## Learning Outcomes

- AI voice-agent design.
- Prompt engineering for conversational workflows.
- Webhook integration.
- REST API concepts.
- Workflow automation using n8n.
- Google Sheets integration.
- Testing and handling automation events.

---

**Project Type:** AI Agent & Workflow Automation Prototype
