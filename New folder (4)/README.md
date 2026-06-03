# RAG Chatbot

A simple Retrieval-Augmented Generation (RAG) chatbot built with:

- LangChain
- OpenAI
- FAISS Vector Database

## Features

- Document ingestion
- Vector embeddings
- Similarity search
- Context-aware responses
- OpenAI LLM integration

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/rag-chatbot.git
cd rag-chatbot
```

### Create Virtual Environment

```bash
python -m venv venv
```

Activate:

Linux/macOS:

```bash
source venv/bin/activate
```

Windows:

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment

Create a `.env` file:

```env
OPENAI_API_KEY=your_api_key
```

## Add Your Documents

Place your documents inside the `data/` folder.

Example:

```text
data/sample.txt
```

## Create Vector Database

```bash
python ingest.py
```

Expected output:

```text
Vector database created successfully.
```

## Run Chatbot

```bash
python app.py
```

Example:

```text
You: What is RAG?

Bot: RAG stands for Retrieval-Augmented Generation.
```

## Architecture

```text
User Question
      │
      ▼
FAISS Retriever
      │
      ▼
Relevant Chunks
      │
      ▼
OpenAI LLM
      │
      ▼
Generated Response
```

## Future Improvements

- Streamlit UI
- Conversation memory
- PDF support
- Hybrid search
- PostgreSQL + pgvector
- Authentication
- Docker deployment

## License

MIT