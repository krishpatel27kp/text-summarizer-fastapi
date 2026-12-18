# Conversation Summarizer (T5-Small + FastAPI)

A lightweight web application that summarizes multi-turn conversations and dialogues using a fine-tuned Hugging Face **T5-small** model served via **FastAPI**.

## Features
- Fine-tuned `t5-small` transformer model for dialogue summarization
- FastAPI backend with REST endpoint (`/summarize/`)
- Clean, responsive HTML/CSS/JavaScript frontend with async `fetch` API
- Automatic GPU/MPS/CPU device detection via PyTorch

## Tech Stack
- **Backend:** Python, FastAPI, Uvicorn, Pydantic, Jinja2
- **ML / NLP:** PyTorch, Hugging Face Transformers (`T5-small`), SentencePiece
- **Frontend:** HTML5, CSS3, Vanilla JavaScript

## Project Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/krishpatel27kp/text-summarizer-fastapi.git
   cd text-summarizer-fastapi