# Shopee Affiliates – n8n Automation

n8n workflow that finds electronics accessory deals with the Shopee Affiliate GraphQL API and posts selected offers to Telegram every 30 minutes. Errors are handled by the same workflow through its Error Trigger branch.

## Stack

n8n · Shopee Affiliate API · Telegram Bot API · Docker

## Setup

1. Import `workflows/shopee-afiliados-producao.json` into n8n.
2. Replace the placeholder app ID, app secret and chat ID.
3. Connect your Telegram bot credential.
4. Set this workflow as its own Error Workflow.
5. Test in a private chat before activating.

The workflow is sanitized and contains no real credentials. This is a personal project, not a reusable product.
