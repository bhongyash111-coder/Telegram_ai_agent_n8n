This extra file contains quick copyable references for common n8n nodes used in the screenshots:

- Telegram Trigger
  - Event: message
  - Options: parse entities, fetch all updates

- HTTP Request (OpenAI)
  - URL: https://api.openai.com/v1/chat/completions
  - Method: POST
  - Headers: Authorization: Bearer ${OPENAI_API_KEY}

- Telegram sendPhoto
  - chatId: expression from trigger: $json["message"]["chat"]["id"]
  - photo: binary data or URL from OpenAI Images response

Keep this as quick reference when importing or re-creating the workflow.
