# Shopee affiliate offers with n8n

Every 30 minutes, the workflow queries Shopee Brazil's Affiliate GraphQL API
and selects up to three discounted electronics accessories for Telegram.
It prioritizes items new to the day and limits each item to two selections
per day in São Paulo time.

## Setup

1. Import [the workflow](workflows/shopee-afiliados-producao.json) into n8n.
2. In **Build Shopee request**, replace the app ID and secret placeholders
   in your private copy. The [example settings](.env.example) are for reference.
3. Configure a Telegram bot credential and chat ID in **Publish offer**
   and **Send alert**. Test with a private chat before publishing.

The same workflow handles failed automatic runs through **Error Trigger**
→ **Build alert** → **Send alert**. Keep this workflow as its own error
handler. Manual runs and errors set to continue skip this trigger.
