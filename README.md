# Research Copilot

Research Copilot is a hierarchical Retrieval-Augmented Generation (RAG) system for research papers built using Sentence Transformers, FAISS, and local Qwen models. The system first retrieves the most relevant paper using paper-level embeddings and then performs chunk-level semantic retrieval to generate accurate, context-aware responses.

---

## Features

- Hierarchical Retrieval-Augmented Generation (RAG)
- Paper-level semantic retrieval
- Chunk-level retrieval using FAISS
- Local LLM inference using Qwen via Ollama
- Query classification and routing
- Metadata search for uploaded papers
- Persistent vector database
- Source-aware responses
- Built entirely in Python


---

## How It Works

1. Upload research papers.
2. Split papers into overlapping chunks.
3. Generate embeddings using Sentence Transformers.
4. Store chunk embeddings in a FAISS vector database.
5. Generate one embedding per paper for hierarchical retrieval.
6. Embed the user's query.
7. Retrieve the most relevant paper.
8. Retrieve the most relevant chunks from that paper.
9. Generate the final answer using a local Qwen model.

---

## Technologies Used

### Machine Learning

- Sentence Transformers
- FAISS
- Retrieval-Augmented Generation (RAG)
- Ollama
- Qwen 14B

### Python Libraries

- Python
- NumPy
- FAISS
- Sentence Transformers
- Ollama
- JSON

---

## Project Structure

```text
Research-Copilot/

│── ingest.ipynb
│── chat.ipynb
│── README.md
│── requirements.txt

│── papers/

│── vector_db/
│     ├── faiss.index
│     ├── paper.index
│     ├── metadata.json
│     ├── paper_metadata.json
│     └── chunk_embeddings.npy
```

---

## Hardware

Developed and tested on:

- GPU: NVIDIA GeForce RTX 5070 (12 GB VRAM)
- CPU: Intel Core Ultra 7 265K
- RAM: 32 GB
- Operating System: Windows 11

---


## Example

**Question**

```text
What is Multi-Head Attention?
```

**Pipeline**

```text
Question
      │
      ▼
Paper Retrieval
      │
      ▼
Attention Is All You Need
      │
      ▼
Chunk Retrieval
      │
      ▼
Context
      │
      ▼
Qwen
      │
      ▼
Answer
```

---

## Future Improvements (V2)

- Cross-Encoder reranking
- Multi-paper retrieval
- Per-paper FAISS indexes
- Agentic workflow
- Hybrid retrieval (Dense + BM25)
- Web interface
- Conversation memory
- Improved citation support

---

## Author

**Tejaswanth Naraharisetti**

B.Tech in Artificial Intelligence & Machine Learning

This project was built to understand Retrieval-Augmented Generation, semantic search, vector databases, and local LLM inference from first principles.
