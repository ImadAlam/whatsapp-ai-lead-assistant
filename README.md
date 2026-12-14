# WhatsApp AI Lead Assistant (n8n)

An n8n workflow that answers WhatsApp messages with AI, sends service posters, and saves conversations and leads to Google Sheets. TechNova Digital Solutions and its prices are sample data.

## Requirements
- n8n with the `n8n-nodes-whapi` community node
- A Whapi channel, a Google Gemini API key and a Google account

## Setup
1. In n8n, import `whatsapp-ai-lead-assistant.json`.
2. Connect your Whapi, Gemini and Google Sheets credentials.
3. Create a sheet with tabs `Conversations`, `Messages` and `Customers_Leads`, then replace `YOUR_GOOGLE_SHEET_ID` in all three Sheets nodes.
4. In the code node, replace the poster file IDs, number and email.
5. Edit the AI Agent system message for your business.
6. Test, then publish.
