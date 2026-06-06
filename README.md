# 📄 Multi-PDF RAG System

A conversational AI app that lets you upload multiple PDF documents and ask natural-language questions about them — with source citations for every answer.

![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1-412991?logo=openai&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20DB-red)

---

## How It Works

```
PDF Upload → Text Extraction → Chunking → Embedding → Qdrant (in-memory)
                                                              ↓
                          GPT-4.1 ← Retrieved Chunks ← Query Embedding
                              ↓
                       Answer + Source Citations
```

1. **Ingest** — PDFs are parsed with PyMuPDF, split into overlapping chunks (800 chars, 150 overlap), and embedded in parallel batches using `text-embedding-3-large` (3072-dim).
2. **Store** — Chunk vectors are upserted into an in-memory Qdrant collection with cosine similarity.
3. **Retrieve** — At query time the question is embedded and the top-5 closest chunks are fetched.
4. **Generate** — GPT-4.1 answers strictly from retrieved context, cites the source file and page number, and maintains multi-turn conversation history.

---

## Project Structure

```
rag/
├── app.py          # Streamlit chat interface
├── ingest.py       # PDF parsing, chunking, parallel embedding, Qdrant upsert
├── retriever.py    # Query embedding + vector search
├── llm.py          # GPT-4.1 answer generation with history
├── client.py       # OpenAI client initialisation
├── requirements.txt
└── .env.example
```

---

## Quick Start

```bash
# 1. Clone and install
git clone https://github.com/ghobsha10/multi-pdf-rag.git
cd multi-pdf-rag
pip install -r requirements.txt

# 2. Set your API key
cp .env.example .env
# Edit .env and add your OPENAI_API_KEY

# 3. Run
streamlit run app.py
```

Then open `http://localhost:8501`, upload your PDFs, and start chatting.

---

## Tech Stack

| Component | Technology |
|---|---|
| Frontend | Streamlit |
| PDF Parsing | PyMuPDF (fitz) |
| Embeddings | OpenAI `text-embedding-3-large` |
| Vector Store | Qdrant (in-memory) |
| LLM | GPT-4.1 |
| Parallel Embedding | `concurrent.futures.ThreadPoolExecutor` |

---

## Environment Variables

```env
OPENAI_API_KEY=your-openai-api-key-here
```
