# 🧠 AI Medical Assistant – RAG-Based Chatbot

An AI-powered medical chatbot that uses **Retrieval-Augmented Generation (RAG)** to answer questions based on user-uploaded medical documents. Users can upload PDF files, such as medical textbooks, notes, reports and receive context-aware answers generated from the retrieved information.

## 🎓 What is RAG?

**Retrieval-Augmented Generation (RAG)** is an approach that enhances Large Language Models (LLMs) by retrieving relevant information from an external knowledge base before generating a response.

Instead of relying only on the model's pre-trained knowledge, RAG provides relevant document context, helping improve answer relevance and reduce hallucinations.

## ⚙️ How It Works

1. **PDF Upload** – Users upload one or more medical PDF documents.
2. **Text Extraction** – The system extracts text from uploaded files.
3. **Chunking** – Extracted text is split into smaller, manageable chunks.
4. **Embedding Generation** – Google Generative AI converts text chunks into vector embeddings.
5. **Vector Storage** – Embeddings are stored in Pinecone Vector Database.
6. **Semantic Search** – User questions are converted into embeddings to retrieve relevant document chunks.
7. **Answer Generation** – Retrieved context is passed to the LLM through a LangChain RAG pipeline.
8. **Response** – Groq generates a context-aware answer based on the retrieved documents.

## 🏗️ Architecture

```text
                User Uploads PDF
                       |
                       v
                  PDF Loader
                       |
                       v
                  Text Extraction
                       |
                       v
                    Chunking
                       |
                       v
               Google Embeddings
                       |
                       v
                Pinecone Vector DB
                       |
                       |
User Question --------+
       |
       v
Query Embedding
       |
       v
Semantic Search
       |
       v
Retrieved Documents
       |
       v
   LangChain RAG Chain
       |
       v
    Groq LLM
       |
       v
 Generated Answer
```

## ✨ Features

- Upload one or multiple medical PDF documents.
- Extract text and split documents into smaller chunks.
- Generate embeddings using Google Generative AI.
- Store and retrieve document embeddings using Pinecone.
- Perform semantic search to find relevant information.
- Generate context-aware answers using Groq LLM.
- Integrate the RAG pipeline with LangChain.
- FastAPI backend for document upload and question answering.
- Streamlit frontend for user interaction.

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| LLM Provider | Groq API |
| Embeddings | Google Generative AI |
| Vector Database | Pinecone |
| AI Framework | LangChain |
| Backend | FastAPI |
| Frontend | Streamlit |
| Deployment | Render |

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/upload_pdfs/` | Upload one or multiple PDF documents |
| POST | `/ask/` | Ask a question based on uploaded documents |

**Request example for `/ask/`:**

Form Data:
- `question`: Your medical question

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- [uv](https://docs.astral.sh/uv/)
- Google Generative AI API Key
- Groq API Key
- Pinecone API Key

### 1. Clone the Repository

```bash
git clone https://github.com/ketidev/medical-assistant.git
cd medical-assistant
```

### 2. Backend Setup

```bash
cd server

# Create virtual environment
uv venv

# Activate virtual environment (Windows)
.venv\Scripts\activate

# Activate virtual environment (macOS/Linux)
source .venv/bin/activate

# Install dependencies
uv pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the `server` directory:

```env
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=your_pinecone_index_name
```

### 4. Run the Backend

```bash
uvicorn main:app --reload --port 8000
```

Backend API documentation will be available at:

`http://localhost:8000/docs`

### 5. Frontend Setup

Open a new terminal:

```bash
cd client

# Create virtual environment
uv venv

# Activate virtual environment (Windows)
.venv\Scripts\activate

# Install dependencies
uv pip install -r requirements.txt

# Run Streamlit
streamlit run app.py
```

The application will be available at:

`http://localhost:8501`

## 🌐 Deployment

The application is deployed on **Render**.

Backend start command:

```bash
uvicorn main:app --host 0.0.0.0 --port 10000
```

## ⚠️ Disclaimer

This application is intended for educational and informational purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment. Always consult a qualified healthcare professional for medical concerns.

## 👩‍💻 Author

**Keti Khetsuriani**

- GitHub: [@ketidev](https://github.com/ketidev)
- LinkedIn: [Keti Khetsuriani](https://www.linkedin.com/in/ketikhetsuriani/)
