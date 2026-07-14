# 🤖 Customer Support AI

An AI-powered Customer Support Assistant built using FastAPI, Retrieval-Augmented Generation (RAG), Hybrid Search, and Large Language Models to provide accurate, context-aware customer support responses.

The system combines semantic search, keyword search, document retrieval, reranking, and prompt engineering to answer customer queries using an organization's knowledge base.

---

## ✨ Features

- AI-powered customer support assistant
- Retrieval-Augmented Generation (RAG)
- Hybrid Search (Vector Search + BM25)
- Document ingestion and parsing
- Semantic search using embeddings
- Conversation management
- Prompt engineering
- REST API with FastAPI
- Dockerized deployment
- Monitoring support using Prometheus & Grafana
- Modular production-ready architecture

---

# 🏗 Architecture

```

                    User Query
                         │
                         ▼
                  FastAPI Backend
                         │
                         ▼
                  RAG Pipeline
                         │
      ┌──────────────────┴──────────────────┐
      ▼                                     ▼
Vector Search (ChromaDB)          Keyword Search (Elasticsearch)
      │                                     │
      └──────────────┬──────────────────────┘
                     ▼
               Hybrid Retrieval
                     │
                     ▼
                 Reranker
                     │
                     ▼
             Prompt Engineering
                     │
                     ▼
                OpenAI GPT Model
                     │
                     ▼
              AI Generated Response



| Category         | Technologies           |
| ---------------- | ---------------------- |
| Backend          | FastAPI                |
| Language         | Python 3.11            |
| LLM              | OpenAI GPT             |
| Vector Database  | ChromaDB               |
| Search           | Elasticsearch          |
| Database         | PostgreSQL             |
| Cache            | Redis                  |
| Containerization | Docker, Docker Compose |
| Monitoring       | Prometheus, Grafana    |
| Embeddings       | OpenAI Embeddings      |
| OCR              | Unstructured           |

