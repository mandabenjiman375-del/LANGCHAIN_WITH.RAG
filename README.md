# RAG API with Groq + LangChain

A Retrieval-Augmented Generation (RAG) API built using FastAPI, LangChain, FAISS, HuggingFace Embeddings, Cross-Encoder Re-ranking, and Groq LLM.

## Features

* FastAPI REST API
* LangChain document processing
* FAISS vector database
* HuggingFace embeddings
* Cross-Encoder re-ranking
* Groq LLM integration
* Semantic search
* Context-aware question answering

---

# Tech Stack

* Python
* FastAPI
* LangChain
* FAISS
* HuggingFace Transformers
* Sentence Transformers
* Groq API
* Uvicorn

---

# Project Workflow

1. Load text documents
2. Split documents into chunks
3. Generate embeddings
4. Store vectors in FAISS
5. Retrieve relevant chunks
6. Re-rank chunks using Cross-Encoder
7. Send context to Groq LLM
8. Generate final answer

---

# Folder Structure

```bash
project/
│
├── main.py
├── arjun reddy.txt
├── requirements.txt
└── README.md
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/rag-api.git
cd rag-api
```

## Create Virtual Environment

```bash
python -m venv venv
```

## Activate Environment

### Windows

```bash
venv\Scripts\activate
```

### Linux / Mac

```bash
source venv/bin/activate
```

---

# Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Run the API

```bash
python main.py
```

Server runs on:

```bash
http://localhost:10000
```

---

# API Endpoints

## Home Endpoint

```http
GET /
```

Response:

```json
{
  "message": "RAG API Running"
}
```

---

## Ask Question Endpoint

```http
POST /ask
```

Request Body:

```json
{
  "query": "What is the story about?"
}
```

Sample Response:

```json
{
  "query": "What is the story about?",
  "answer": "Generated answer from document",
  "sources": []
}
```

---

# RAG Architecture

```text
Text File
   ↓
Chunking
   ↓
Embeddings
   ↓
FAISS Vector Store
   ↓
Retriever
   ↓
Cross Encoder Re-ranking
   ↓
Groq LLM
   ↓
Final Answer
```

---

# Models Used

## Embedding Model

```text
sentence-transformers/all-mpnet-base-v2
```

## Re-ranking Model

```text
cross-encoder/ms-marco-MiniLM-L-6-v2
```

## LLM

```text
llama-3.1-8b-instant
```

---

# Future Improvements

* PDF support
* Multi-document RAG
* Chat history memory
* Streamlit frontend
* Hybrid search
* Metadata filtering
* Docker deployment

---

# Author

Benjamin Manda

AI/ML & Generative AI Developer
