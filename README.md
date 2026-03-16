# RAG System (Retrieval-Augmented Generation)

This project implements a **Retrieval-Augmented Generation (RAG)** pipeline that:

* Loads documents (PDFs)
* Splits them into chunks
* Embeds them into a vector database
* Retrieves relevant context
* Feeds it into an LLM for better, grounded responses

It uses:

* `LangChain`
* `ChromaDB`
* `OpenAI embeddings + chat model`
* `uv` for dependency management

---

## Features

* Load PDF files (single or directory)
* Smart text chunking
* Embedding using OpenAI
* Persistent vector database (Chroma)
* Semantic search for context retrieval
* LLM-based answering using retrieved context

---

## Project Structure

```
rag-project/
│
├── data/                  # PDF files
├── store/                    # Vector database (Chroma)
├── main.py                # Main pipeline
├── RAG.ipynb                # NoteBook
├── .env                   # API keys
├── pyproject.toml         # uv dependencies
└── README.md
```

---

## Dependencies

This project uses `uv` instead of pip.

### Required libraries:

```python
import json
import tiktoken
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_community.document_loaders import PyPDFDirectoryLoader, PyPDFLoader
from langchain_community.vectorstores import Chroma
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from dotenv import load_dotenv
import os
from IPython.display import Markdown
```

---

## Setup Instructions (Using `uv`)

### 1. Install `uv`

```bash
pip install uv
```

---

### 2. Initialize Project

```bash
uv init rag-project
cd rag-project
```

---

### 3. Add Dependencies
use pyproject.toml to sync dependencies

```bash
uv sync
```

---

### 4. Create `.env` File

```env
OPENAI_API_KEY=your_api_key_here
```

---

### 5. Load Environment Variables

```python
from dotenv import load_dotenv
load_dotenv()
```

---


## Full Pipeline Summary

1. Load PDFs
2. Split into chunks
3. Embed chunks
4. Store in Chroma DB
5. Retrieve relevant chunks
6. Pass to LLM with prompt
7. Generate answer

---

## Notes & Tips

* Adjust `chunk_size` depending on your use case
* Increase `k` in retriever for more context
* Use persistent DB to avoid recomputing embeddings
* Token limits matter → use `tiktoken` if needed

---

## Future Improvements

* Add a web interface (FastAPI / Streamlit)
* Support more file types (TXT, DOCX)
* Add reranking
* Add hybrid search (keyword + vector)
* Dockerize the app

---

## Conclusion

This RAG system allows you to **ground LLM responses in your own data**, making outputs:

* More accurate
* Context-aware
* Useful for real-world applications

---