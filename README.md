# PDF RAG Chatbot

A beginner-friendly Retrieval-Augmented Generation (RAG) chatbot built using Python, LangChain, Chroma/FAISS, and LLMs like OpenAI or Ollama.

This project allows users to:

* Upload PDF documents
* Split text into chunks
* Generate embeddings
* Store embeddings in a vector database
* Ask questions about the PDF
* Receive context-aware answers from an LLM

---

# Features

* PDF document loading
* Text chunking using RecursiveCharacterTextSplitter
* Embedding generation
* Vector database integration (Chroma / FAISS)
* Semantic similarity search
* RAG pipeline
* OpenAI and Ollama support
* Beginner-friendly structure

---

# Tech Stack

* Python
* LangChain
* Chroma / FAISS
* OpenAI API / Ollama
* Jupyter Notebook

---

# Project Structure

```text
project/
│
├── app.ipynb
├── data/
│   └── sample.pdf
├── .env
├── requirements.txt
├── README.md
└── venv/
```

---

# Installation

## 1. Clone Repository

```bash
git clone https://github.com/yourusername/pdf-rag-chatbot.git
cd pdf-rag-chatbot
```

---

## 2. Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux/Mac

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Environment Variables

Create a `.env` file:

```env
OPENAI_API_KEY=your_api_key_here
```

---

# Running the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook and run cells step-by-step.

---

# Example Workflow

1. Load PDF
2. Split text into chunks
3. Generate embeddings
4. Store embeddings in vector DB
5. Ask questions
6. Retrieve relevant chunks
7. Generate answer using LLM

---

# Example Question

```text
What are the key topics discussed in the PDF?
```

---

# Future Improvements

* Streamlit UI
* Chat history
* Multiple PDF support
* Hybrid search
* Better chunking strategies
* Conversational memory
* Deployment

---

# Learning Goals

This project helps in understanding:

* RAG architecture
* Embeddings
* Vector databases
* Semantic search
* LLM integration
* LangChain workflows

---

# Author

Built as a learning project for exploring AI, LangChain, and RAG systems.
