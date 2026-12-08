# WhatsApp AI Restaurant Assistant

A sanitized n8n portfolio project that uses WhatsApp, an AI agent, OpenAI, and Google Sheets to provide restaurant FAQs, menu information, and a name-and-items order capture workflow.

> This workflow is inactive and is not production-ready. It has no credentials or private integration values. Configure and test it in n8n before any live use.

## Project overview

The workflow receives WhatsApp messages, sends the message text to an AI Agent, and returns the agent's response through WhatsApp. The agent is configured to use Google Sheets as its primary data source for:

- Restaurant FAQ information
- Menu items and details
- Customer and order details

When a customer provides a name and requested items, the original workflow is designed to append those details to a Google Sheet after confirmation.

## Problem it solves

The project demonstrates a conversational interface for common restaurant questions and order collection. Instead of handling every response with fixed rules, it uses an AI agent with Sheets-backed tools for menu, FAQ, and order data.

This repository demonstrates workflow architecture; it does not provide deployed business services or verified restaurant data.

## Features

- Receives WhatsApp messages through the WhatsApp Trigger
- Routes incoming text to an n8n AI Agent
- Uses an OpenAI chat model
- Maintains a 10-message windowed conversation buffer
- Provides menu and FAQ lookup tools backed by Google Sheets
- Appends collected name and item data to a customer/order sheet
- Sends the agent response back through WhatsApp

The workflow prompt also directs the agent to ask for the customer name and requested items before recording an order.

## Workflow architecture

```text
WhatsApp customer
  -> WhatsApp Trigger
  -> AI Agent
      -> OpenAI Chat Model
      -> Simple Memory
      -> Menu Google Sheets tool
      -> FAQ Google Sheets tool
      -> Customer Details Google Sheets tool
  -> Send WhatsApp message
```

### WhatsApp

The WhatsApp Trigger receives messages and provides the incoming text as:

```text
$json.messages[0].text.body
```

The Send message node sends the AI Agent output back to the configured recipient. In this sanitized export, both the WhatsApp phone number ID and recipient number are placeholders.

### AI Agent

The AI Agent receives the incoming WhatsApp text and uses a system prompt focused on:

- Polite restaurant customer support
- Menu, FAQ, and order-sheet lookups
- Asking for missing name and item details
- Confirming an order before recording it
- Avoiding unsupported information

The Agent is connected to the OpenAI Chat Model and Simple Memory nodes.

### Google Sheets

Three Google Sheets tools are connected to the AI Agent:

| Node | Intended use |
| --- | --- |
| menu | Read menu items, prices, categories, or availability |
| FAQ | Read policy, timing, location, delivery, payment, and reservation answers |
| detials | Append customer name, items, date, time, and status |

The original Google document and sheet identifiers have been replaced with placeholders.

## Technologies used

- n8n
- WhatsApp Cloud API nodes
- n8n LangChain AI Agent
- OpenAI chat model
- n8n memory buffer
- Google Sheets
- n8n expression syntax and JSON workflow exports

## n8n import instructions

1. Install or open an n8n instance.
2. Import `workflow.json` using **Import from File**.
3. Keep the workflow inactive.
4. Create the following credentials inside n8n:
   - WhatsApp Trigger credential
   - WhatsApp Send credential
   - OpenAI credential
   - Google Sheets OAuth credential
5. Assign the credentials to the corresponding nodes.
6. Replace `[WHATSAPP_PHONE_NUMBER_ID]` with your WhatsApp phone number ID.
7. Replace `[RECIPIENT_PHONE_NUMBER]` with a controlled test recipient.
8. Replace `[GOOGLE_SHEET_ID]` with the test spreadsheet ID.
9. Replace `[MENU_SHEET]`, `[FAQ_SHEET]`, and `[CUSTOMER_ORDERS_SHEET]` with real sheet names or IDs.
10. Test using synthetic messages and a disposable spreadsheet.
11. Activate only after all private values and expected behavior are verified.

Do not activate the workflow until it has been reviewed for the WhatsApp recipient, OpenAI model, Google Sheets permissions, and customer data handling.

## Credential configuration

The export contains no credential objects or credential IDs. Configure credentials locally in n8n.

Required credentials:

- **WhatsApp Trigger API** for the trigger webhook
- **WhatsApp API** for outbound messages
- **OpenAI API** for the chat model
- **Google Sheets OAuth** for all menu, FAQ, and order tools

Never commit bot tokens, API keys, OAuth tokens, private sheet URLs, phone numbers, webhook IDs, or n8n credential exports.

## Testing with synthetic data

1. Import the workflow while it remains inactive.
2. Use a disposable Google Sheet with synthetic menu, FAQ, and order rows.
3. Configure the workflow with a test WhatsApp account and test recipient.
4. Run manual or pinned executions only.
5. Test FAQ, menu, incomplete-order, and complete-order prompts.
6. Confirm that no real customer information is written to the test sheet.
7. Review agent responses before live activation.

## Known limitations

- The export is not production-ready.
- Credentials and private integration values are intentionally absent.
- The workflow does not validate WhatsApp recipient input or customer order completeness beyond agent prompting.
- The order append tool relies on the agent to supply `name` and `item`.
- The system prompt asks for confirmation, but confirmation behavior should be tested explicitly.
- Google Sheets availability and data quality directly affect answers.
- The workflow can expose stored customer/order data only according to the configured credential and sheet permissions.
- Conversation memory uses a custom session key based on incoming message text rather than a stable Telegram/WhatsApp customer identifier.
- The original workflow was not tested as a deployed production service.
- The included chat model setting and sheet contents require validation for the target use case.
- Personal data handling, retention, consent, and deletion requirements have not been implemented in this project.
