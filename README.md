# AI GuideHub Chatbot API

A Django REST Framework application providing an AI chatbot powered by Google's Gemini 2.5 Flash model and orchestrated via LangChain. The bot serves as a strict "Platform AI Assistant", retaining conversation histories and delivering strict, unstyled plaintext responses.

## Overview

This project provides endpoints to interact with the AI assistant. It validates users via an email-based start point, which generates a unique `session_id`. This `session_id` tracks multi-turn chat history (retained up to 20 turns) directly in Django's session backend, providing a continuous conversation flow independent of the frontend client.

### Key Features
- **LangChain Integration:** Uses `ChatGoogleGenerativeAI` to leverage the **gemini-2.5-flash** model.
- **Persistent Conversation history:** Backed by Django Sessions. Keeps the last 20 conversation turns per session ID.
- **Strict Response Formatting:** An internal post-processor strips structural Markdown, headers, lists, emojis, and codeblocks to guarantee plain text output, per the system prompt.
- **Stateless REST Interaction:** While sessions hold the memory, the API itself uses standard stateless REST requests via a custom generated `session_id`.

## Prerequisites
- Python 3.9+
- A Google API Key with access to Google Generative AI (Gemini).

## Installation & Setup

1. **Clone & Environment Setup:**
   ```bash
   python -m venv .venv
   
   # Activate on Windows
   .venv\Scripts\activate    
   
   # Or on macOS/Linux
   # source .venv/bin/activate
   ```

2. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure Environment Variables:**
   Create a `.env` file in the root directory and add your Google Gemini API key:
   ```env
   GEMINI_API_KEY=your_google_gemini_api_key_here
   ```

4. **Initialize Database:**
   ```bash
   python manage.py migrate
   ```

5. **Run the Development Server:**
   ```bash
   python manage.py runserver
   ```

## API Documentation

### 1. Initialize a Session
**Endpoint:** `POST /api/set_email/`

Sets the user's email and returns a unique `session_id` required for chatting.

**Request Body:**
```json
{
  "email": "user@example.com"
}
```

**Response (200 OK):**
```json
{
  "message": "Email set successfully: user@example.com. You can now use the chatbot.",
  "session_id": "user@example.com_a1b2c3d4"
}
```

### 2. Chat with the AI
**Endpoint:** `POST /api/chat/`

Send a message to the AI and receive a response, utilizing context from previous exchanges.

**Request Body:**
```json
{
  "message": "What is the template for writing a risk report?",
  "session_id": "user@example.com_a1b2c3d4"
}
```

**Response (200 OK):**
```json
{
  "response": "Ensure you identify the core risk first followed by immediate mitigation steps and long term controls..."
}
```

## System Persona Configuration

The bot's personality and instructions are explicitly defined by `SYSTEM_PROMPT` in `chatbot/views.py`. To alter the assistant’s behavior, permissions, or scope, update that string.

## Technical Details & Notes

- **Authentication:** For simplicity in integration, endpoints do not require token-based auth like JWT. Access is gated by passing the generated `session_id` obtained from `/api/set_email/`.
- **History Limits:** To prevent hitting token limits on extended conversations, the app silently maintains only the last `20` exchanges.
- **Model:** Currently set to use `gemini-2.5-flash` with a low temperature (`0.3`) to deliver precise, factual, non-creative responses.
