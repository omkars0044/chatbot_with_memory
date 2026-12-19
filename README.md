# Chatbot with Conversation Memory

A minimal Streamlit chat interface using Google's Gemini API. Conversation history is held in Streamlit session state and sent with each request so the model can respond with prior turns as context.

## Problem and scope

Stateless model calls do not know what a user said earlier. This project demonstrates short-lived, per-session conversation context in a small web UI. It is a learning demo, not durable memory or a production chatbot.

## Features

- Streamlit chat input and chat-message rendering.
- Conversation turns are appended to `st.session_state` and the full history is sent to Gemini on each turn.
- A sidebar button clears the current session's conversation.
- Exceptions from the Gemini call are displayed as an in-chat error response.

## Architecture

```mermaid
flowchart LR
    U[User message] --> UI[Streamlit app]
    UI --> S[st.session_state conversation]
    S --> G[Gemini generate_content: full history]
    G --> S
    S --> UI
```

## Memory behavior

The `conversation` list is the memory implementation; there is no vector store, database, summarization, or server-side conversation store. It survives Streamlit reruns within the same session, is cleared by the sidebar action, and is not shared across sessions. Each request sends the full accumulated message list, so token usage and latency can grow with the conversation.

## Setup

Requires Python 3.10 or newer.

```bash
git clone https://github.com/omkars0044/chatbot_with_memory.git
cd chatbot_with_memory
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
cp .env.example .env               # Windows: copy .env.example .env
streamlit run app.py
```

Set `GOOGLE_API_KEY` in `.env` to a key you control. The application uses the `gemini-3.5-flash` model name in source.

## Error handling and security

- The Gemini call is wrapped in a broad exception handler and its error text is shown in the UI; there is no retry or structured error classification.
- Messages are sent to Google's API. Do not enter personal, confidential, or regulated information unless you have approval and suitable data-handling controls.
- Session-state memory is temporary application state, not secure or durable storage. There is no authentication or retention management.
- The app renders prior messages with `st.markdown`; treat model output and user text as untrusted content.

## Testing and evaluation

No automated tests or evaluation data are included. Manually verify multi-turn context, clear-chat behavior, missing/invalid credentials, and provider errors using non-sensitive prompts.

## Limitations and future work

- Full-history prompting can grow without bound. Add a context window policy or summarization, explicit timeouts, clearer provider errors, and tests.
- Add durable memory only with explicit user consent, retention limits, and access controls.

## License

No license file is present. All rights are reserved unless the repository owner adds a license.
