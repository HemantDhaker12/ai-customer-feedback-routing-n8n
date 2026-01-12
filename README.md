# AI Customer Feedback Routing Workflow (n8n)

This repository contains an n8n workflow that automates customer feedback handling using AI-assisted intent classification and rule-based routing.

## Overview

The workflow processes incoming customer feedback submitted via a form and uses an LLM to classify the message into one of the following categories:

- Complaint
- Compliment
- Feature Request

Based on the classification, the workflow automatically triggers the appropriate downstream actions.

## Workflow Logic

1. Customer submits feedback through a form
2. AI model analyzes the message and determines feedback type
3. Feedback is routed using rule-based logic
4. Actions are executed based on feedback type:
   - Complaints:
     - Stored in Airtable
     - Team notified via Slack
     - Acknowledgement email sent via Gmail
   - Compliments:
     - Stored in Airtable
     - Team notified via Slack
   - Feature Requests:
     - Stored in Airtable
     - Team notified via Slack

## Tools & Services Used

- n8n (self-hosted)
- AI model via HTTP / AI Agent node
- Airtable (data storage)
- Slack (internal notifications)
- Gmail (customer communication)

## Design Considerations

- AI is used only for intent classification
- Business logic is handled through deterministic rules
- Workflow is modular and easy to extend
- Credentials are not included in the exported workflow

## Notes

This project was built as a learning exercise to understand real-world automation patterns using n8n and AI, with a focus on clarity, cost awareness, and maintainability.

## How to Use

- Import the workflow JSON into your n8n instance
- Configure credentials for Airtable, Slack, Gmail, and the AI provider
- Adjust routing rules or actions as needed
