# 🎙️ Live Voice AI Assistant

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-WebSockets-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![OpenRouter](https://img.shields.io/badge/LLM-OpenRouter%20free%20models-6467F2)](https://openrouter.ai/)

A hands-free, real-time voice assistant for the browser. Speak naturally; when you pause, the app sends your words to an LLM and shows the polished result. No buttons to press, and it runs on **free** models.

Built with **FastAPI**, **WebSockets**, the browser **Web Speech API** and **OpenRouter** (for example `meta-llama/llama-3.3-70b-instruct:free`).

## ✨ Features

- **Live speech recognition** with words streaming onto the screen as you talk
- **Automatic silence detection:** choose a 1.5 s, 2 s or 3 s pause and the AI runs by itself
- **Four AI modes**
  - Clean up grammar and filler words
  - Summarise into bullet points and action items
  - Conversational Q&A
  - Translate to English
- **WebSocket streaming** between browser and FastAPI backend, with loading and error states
- **Zero cost:** browser speech recognition plus OpenRouter free-tier models
- **Safe by design:** the API key stays on the server and is read from `.env`

## 🧩 How it works

```mermaid
sequenceDiagram
  participant B as Browser (Web Speech API)
  participant S as FastAPI /ws/transcribe
  participant O as OpenRouter LLM
  B->>B: Listen, build transcript
  B->>B: Silence timer fires (1.5 / 2 / 3 s)
  B->>S: WebSocket: {text, instruction}
  S-->>B: llm_start
  S->>O: Chat completion (async httpx)
  O-->>S: Refined text
  S-->>B: llm_result (or error)
```

## 🛠️ Tech stack

| Layer | Choice |
|---|---|
| Backend | Python, FastAPI, Uvicorn, WebSockets |
| LLM access | OpenRouter API via async `httpx` |
| Frontend | Vanilla HTML, CSS and JavaScript, Web Speech API |
| Config | `python-dotenv` |

## 📁 Project structure

```
live_voice_openrouter_app/
  main.py             FastAPI app: serves the UI and the /ws/transcribe WebSocket
  static/index.html   single-page UI: mic control, mode and silence settings, results
  requirements.txt
  .env.example        template for your API key
```

## 🚀 Getting started

```bash
git clone https://github.com/bhavy11/live_voice_openrouter_app.git
cd live_voice_openrouter_app

python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and add a free key from [openrouter.ai](https://openrouter.ai/):

```env
OPENROUTER_API_KEY=your-openrouter-key
OPENROUTER_MODEL=meta-llama/llama-3.3-70b-instruct:free
```

Start the server:

```bash
uvicorn main:app --reload --port 8000
```

Open <http://localhost:8000> in **Chrome or Edge**, click **Start Hands-Free Mic**, allow microphone access and start talking.

## 📝 Notes

- Speech recognition uses the browser's built-in engine, so Chrome or Edge works best. Firefox does not support it.
- Free models can be rate-limited or busy; the app shows the API error if that happens.

## 🔭 Ideas for next steps

- Stream LLM tokens back as they are generated
- Save and export transcripts
- More modes (email draft, meeting notes) and a language selector
- Docker image and deployment

## 👤 Author

**Bhavya Lakhara** · [GitHub](https://github.com/bhavy11) · [LinkedIn](https://linkedin.com/in/bhavya-lakhara-a598751b4)
