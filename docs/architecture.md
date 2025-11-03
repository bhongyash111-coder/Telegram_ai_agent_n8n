# Architecture

High level components:

- Telegram: message source and destination (users)
- n8n: automation/orchestration platform where the workflows live
- OpenAI: provides Chat completions (LLM responses) and Images API (DALL·E / image generation)
- Storage: optional short-term memory (Window Buffer) via n8n database or external DB

Node flows:
- Telegram Trigger -> AI Agent (OpenAI) -> (optional) Image generation -> Telegram sendPhoto/sendMessage

Resiliency:
- Use retries on HTTP nodes
- Handle rate-limit responses from OpenAI and queue messages if necessary

Security:
- Keep API keys in environment variables / secrets manager
- Do not commit `.env` or secrets.json
