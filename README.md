# 🤖 Telegram + n8n AI Agent Bot

This repository demonstrates how I built a **Telegram bot** powered by **n8n** and **OpenAI (ChatGPT + DALL·E)**.  
The bot receives user messages on Telegram, processes them through n8n workflows, and responds with AI-generated text or images — fully automated.

---

## 🖼️ Workflow Preview

| n8n Workflow | Telegram Response |
|:-------------:|:----------------:|
| ![Workflow Screenshot](https://github.com/bhongyash111-coder/Telegram_ai_agent_n8n/blob/main/assets/WhatsApp%20Image%202025-11-03%20at%2013.20.30_77af34d4.jpg) | ![Telegram Chat Screenshot](https://github.com/bhongyash111-coder/Telegram_ai_agent_n8n/blob/main/assets/WhatsApp%20Image%202025-11-03%20at%2013.20.35_3977e8dd.jpg) |

---

## 🧠 Overview

This project connects **Telegram**, **n8n**, and **OpenAI** to create an interactive conversational agent.  
The bot intelligently replies to text prompts and can generate and send images using the OpenAI Images API (DALL·E).

**Features:**
- Handles real-time Telegram messages.
- Uses OpenAI’s GPT models for chat responses.
- Generates images using DALL·E.
- Returns replies or photos directly to the Telegram chat.
- Error handling for invalid prompts, API limits, and timeouts.

---

## ⚙️ How the Bot Works (Step-by-Step)

### 1️⃣ Telegram Trigger
The workflow begins with a **Telegram Trigger** node that listens for incoming messages from users.

### 2️⃣ AI Agent (OpenAI)
The message text is passed into an **AI Agent** or **HTTP Request** node configured for OpenAI.  
This sends the message as a prompt to ChatGPT and receives the AI’s response.

### 3️⃣ Conversation Memory (Optional)
You can include a **Window Buffer Memory** node or use n8n’s built-in data store to maintain short-term context, making the conversation feel more continuous.

### 4️⃣ Conditional Routing
If the AI’s reply requests an image (detected by keywords like “generate an image of…”), the workflow routes the text prompt to **OpenAI Image Generation API (DALL·E)**.

### 5️⃣ Telegram Response
Finally, the bot replies to the user:
- **Text message** → via `sendMessage` node.  
- **Image** → via `sendPhoto` node.

### 6️⃣ Error Handling
n8n retry logic and error branches handle:
- Invalid or empty prompts  
- OpenAI API limits or timeouts  
- Telegram send errors  

A fallback message is sent to inform users if something goes wrong.

---

## 🔑 Environment Variables

Create a `.env` file in your root directory (or set variables in your deployment environment):

```bash
TELEGRAM_BOT_TOKEN=<your_telegram_bot_token>
OPENAI_API_KEY=<your_openai_api_key>
N8N_WEBHOOK_URL=<your_public_n8n_webhook_url>
