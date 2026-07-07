# 📚 RAG ChatBot using TinyLlama + LangChain + FAISS

> A lightweight Retrieval-Augmented Generation (RAG) chatbot that allows users to upload PDF documents and ask questions based on their contents. Built with Streamlit, LangChain, FAISS, Hugging Face Embeddings, and Ollama.

---

## 🚀 Project Overview

This project demonstrates how Retrieval-Augmented Generation (RAG) can improve Large Language Model responses by retrieving relevant information from uploaded documents before generating answers.

Instead of relying only on the LLM's pretrained knowledge, the chatbot searches the uploaded PDF, retrieves the most relevant content, and provides context-aware responses.

---

## ✨ Features

- 📄 Upload PDF documents
- 🔍 Automatic document parsing
- ✂️ Intelligent text chunking
- 🧠 Semantic search using FAISS
- 🤖 Local LLM inference using TinyLlama
- 💬 Conversational memory
- ⚡ Fast retrieval pipeline
- 🖥️ Interactive Streamlit UI
- 🗑️ Clear session and vector database
- 🔒 Runs completely offline

---

# 🏗️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Backend |

| Streamlit | Web Interface |

| LangChain | RAG Pipeline |

| FAISS | Vector Database |

| HuggingFace Embeddings | Text Embeddings |

| Ollama | Local LLM Runtime |

| TinyLlama | Language Model |

| PyPDFLoader | PDF Processing |

---

# 🧠 RAG Workflow

```text
                User Uploads PDF
                        │
                        ▼
              PDF Document Loader
                        │
                        ▼
           Recursive Text Splitter
                        │
                        ▼
         HuggingFace Embeddings Model
                        │
                        ▼
                FAISS Vector Store
                        │
                        ▼
             Similarity Search (Top-K)
                        │
                        ▼
          Retrieved Relevant Chunks
                        │
                        ▼
       TinyLlama (via Ollama Runtime)
                        │
                        ▼
             Context-Aware Response
```

## 2. Create Virtual Environment

### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

##  Install Ollama

Download Ollama

https://ollama.com/download


##  Pull TinyLlama Model

```bash
ollama pull tinyllama
```

##  Run the Application

```bash
streamlit run app.py
```

Open

```
http://localhost:8501
```

# 📄 How It Works

### Step 1

Upload a PDF document.

↓

### Step 2

PyPDFLoader extracts the text.

↓

### Step 3

The document is split into smaller chunks.

↓

### Step 4

Each chunk is converted into vector embeddings.

↓

### Step 5

Vectors are stored in FAISS.

↓

### Step 6

User asks a question.

↓

### Step 7

Relevant chunks are retrieved.

↓

### Step 8

TinyLlama receives:

- User Question
- Retrieved Context
- Conversation History

↓

### Step 9

The chatbot generates an accurate answer.

---

# 📸 Application Preview

## Home Screen



```
assets/home.png
```

---

## Upload PDF



```
assets/upload.png
```

---

## Chat Interface



```
assets/chat.png
```
## Settings


```
assets/settings.png
```

## Dark mode


```
assets/dark.png
```



---

# 📦 Dependencies

```
streamlit
langchain
langchain-community
langchain-ollama
faiss-cpu
sentence-transformers
pypdf
ollama
```

---

# 🧩 Key Components

### Document Loader

- Reads PDF files
- Extracts text

### Text Splitter

- Chunk Size: 300
- Overlap: 50

### Embedding Model

```
sentence-transformers/all-MiniLM-L6-v2
```

### Vector Database

```
FAISS
```

### Retriever

```
Top K = 2
```

### LLM

```
TinyLlama
```

### Memory

```
ConversationBufferMemory
```

---

# 🔥 Future Improvements

- Multiple PDF support
- Chat history sidebar
- Source citation
- Streaming responses
- Hybrid Search (BM25 + Vector)
- Better reranking
- Docker deployment
- Multi-model support
- Authentication
- Dark Mode

---

# 🎯 Learning Outcomes

This project demonstrates practical knowledge of:

- Retrieval-Augmented Generation (RAG)
- Large Language Models (LLMs)
- Vector Databases
- Semantic Search
- Prompt Engineering
- LangChain
- Embeddings
- Conversational AI
- Local AI Deployment
- Streamlit Development

---









