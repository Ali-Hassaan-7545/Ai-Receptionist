# 🎙️ AI Voice Receptionist — Bella Vista Restaurant

A fully functional **AI-powered voice receptionist** built with **n8n** that answers customer queries and books real reservations — all through natural voice conversation.

Built as a demo for a fictional Italian restaurant "Bella Vista" 🍝

---

## ✨ Features

- 🎙️ **Voice Input** — Send audio recordings via cURL
- 🧠 **RAG-powered Knowledge Base** — Answers menu, timings, pricing, location queries
- 💬 **Conversational Memory** — Remembers context across multiple turns
- 📅 **Real Bookings** — Creates events directly in Google Calendar
- 🔊 **Natural Voice Response** — Human-like AI voice replies
- 🛡️ **No Hallucination** — Politely handles unknown questions

---

## 🛠️ Tech Stack

| Component | Tool |
|-----------|------|
| Orchestration | n8n |
| Speech-to-Text | Groq (Whisper) |
| LLM | OpenRouter (Gemini 2.5 Flash) |
| Embeddings | Google Gemini |
| Vector Store | Qdrant |
| Booking | Google Calendar API |
| Text-to-Speech | ElevenLabs |
| Memory | n8n Simple Memory |

---

## 📁 Project Structure