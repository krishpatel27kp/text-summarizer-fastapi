# Conversation Summarizer (T5-Small + FastAPI)

A lightweight web application that summarizes multi-turn conversations and dialogues using a fine-tuned Hugging Face T5-small model served via FastAPI.

## Features
The FastAPI backend exposes a `/summarize/` endpoint and an HTML/CSS/JavaScript frontend. The app uses CUDA when available, otherwise CPU.

## Tech stack
Python, FastAPI, Uvicorn, Pydantic, Jinja2, PyTorch, Hugging Face Transformers, SentencePiece, HTML, CSS and JavaScript.

## Project setup
Clone the repository and create a virtual environment:

```bash
git clone https://github.com/krishpatel27kp/text-summarizer-fastapi.git
cd text-summarizer-fastapi
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on macOS/Linux or `.venv\Scripts\activate` on Windows.

Install application dependencies with `python -m pip install -r requirements.txt`.

### Model files
The app loads both model and tokenizer from `./saved_summary_model` at startup. This directory is not included in the repository.

Place a compatible fine-tuned T5 model and tokenizer saved with Hugging Face `save_pretrained` in `saved_summary_model/` at the repository root before starting the server.

The supplied `NoteBook/text_summarizer_fineTune_T5.ipynb` is a starting point for fine-tuning `t5-small`. It reads `samsum-train.csv` and `samsum-validation.csv` from the notebook's working directory, with `dialogue` and `summary` columns. These CSV files are not included. Supply SAMSum data in that format, set up a notebook/training environment including Jupyter, NumPy, pandas and the Transformers Trainer dependencies, and run the notebook. The notebook saves the model and tokenizer to `./saved_summary_model`; copy that directory to the repository root if created elsewhere. Fine-tuning may require substantial compute and downloads. Versions are not pinned.

### Run
From the repository root, with the model directory in place, run `uvicorn app:app --reload`.

Open `http://127.0.0.1:8000/` for the web interface or `http://127.0.0.1:8000/docs` for interactive API documentation. The `/summarize/` endpoint accepts a JSON object with a `dialogue` field.

## Saved notebook run

The saved notebook samples 4,000 training and 500 validation dialogues from the SAMSum CSVs (random seed 42). After six epochs, it records training loss 0.360656 and validation loss 0.354614. These are training-time losses, not ROUGE or a held-out test score. This run was not independently reproduced here.
