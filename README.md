# Minimal RAG Prototype

A tiny Retrieval-Augmented Generation (RAG) demo in Python.  
It loads a few `.txt` files, splits them into chunks, builds a vector index (FAISS), retrieves the most relevant chunks, and asks an LLM (Ollama by default) to answer using only that context.

---

## ✨ Features
- Loads & embeds 3+ text files from `data/`
- Overlapping chunking
- Vector search with FAISS
- Simple CLI (type a question → get an answer)
- Web UI with Streamlit (alternative to CLI)
- Shows sources with score % + snippet
- “I don’t know” guardrail when context is missing
- LLM: Ollama (Llama 3) by default; optional OpenAI API

---

## 📂 Project Structure
```
rag-minimal/
├─ data/            # .txt knowledge files
│  ├─ animals.txt
│  ├─ planets.txt
│  └─ history.txt
├─ artifacts/       # auto-saved index & metadata (created on first run)
├─ rag_cli.py       # main script (CLI version)
├─ streamlit_app.py # Streamlit web UI version
├─ README.md
├─ requirements.txt
└─ .gitignore
```
