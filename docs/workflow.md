# Workflow details

Node-by-node explanation (matching the screenshot):

1. Telegram Trigger (Listen for incoming events)
   - Listens for `message` updates
   - Passes `chat.id` and `message.text` into the workflow

2. AI Agent (Conversational Agent)
   - Calls OpenAI Chat Completion with prompt built from user message plus optionally recent conversation context
   - Use Window Buffer Memory to keep short conversation history for better context

3. Tool Output Parser
   - Post-process AI output to detect requests (like `generate_image: <prompt>`)

4. Generate image in DALL·E (HTTP Request node)
   - Calls OpenAI Images API with the parsed prompt
   - Receives image URL or base64

5. Telegram (sendPhoto / sendMessage)
   - If image: `sendPhoto` with the image URL or uploaded file
   - If text: `sendMessage` back to the chat

6. Correct errors (optional)
   - Error branch that notifies the user and logs execution details


Tips:
- Test the prompt handling thoroughly; AI may deviate. Use validation and sanitization steps.
- If you want image variants, add parameters for `n` and `size` to the image request.
