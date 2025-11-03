# Installation

This document provides step-by-step installation notes to run the n8n + Telegram bot locally (or on a server).

1. Install n8n (recommended using Docker):
   - Docker:
     - `docker run -it --rm --name n8n -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n`
   - Or use the n8n desktop app for quick testing.

2. Configure environment variables:
   - TELEGRAM_BOT_TOKEN — from BotFather
   - OPENAI_API_KEY — from OpenAI dashboard
   - (Optional) N8N_BASIC_AUTH_USER and N8N_BASIC_AUTH_PASSWORD

3. Create or import the workflow in n8n. Replace webhook URLs to match your hosted n8n public URL if needed.

4. Test by sending messages to the Telegram bot and watching n8n executions.
