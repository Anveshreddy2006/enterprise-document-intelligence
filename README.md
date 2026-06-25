# RAG
# 📄 Production-Grade RAG PDF Question Answering System

A Retrieval-Augmented Generation (RAG) application that enables users to upload PDF documents and ask natural language questions based on the document content. The system retrieves the most relevant information using semantic search and generates accurate responses using OpenAI Large Language Models.

---

## 🚀 Features

* Upload PDF documents
* Extract and preprocess PDF text
* Split documents into semantic chunks
* Generate embeddings using OpenAI
* Store embeddings in the Qdrant Vector Database
* Perform semantic similarity search
* Generate context-aware answers using OpenAI LLMs
* Interactive Streamlit web interface
* FastAPI backend for scalable API services

---

## 🛠️ Tech Stack

* Python
* FastAPI
* Streamlit
* OpenAI API
* LlamaIndex
* Qdrant Vector Database

---

## 📂 Project Structure

```
ProductionGradeRAG/
│── main.py
│── streamlit_app.py
│── data_loader.py
│── vector_db.py
│── custom_types.py
│── pyproject.toml
│── README.md
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/shashanksai17/RAG.git
cd RAG
```

### Create a virtual environment

```bash
python -m venv .venv
```

### Activate the virtual environment

**Windows**

```bash
.venv\Scripts\activate
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

or

```bash
uv sync
```

---

## 🔑 Configure Environment Variables

Create a `.env` file and add your OpenAI API key.

```env
OPENAI_API_KEY=your_api_key
```

---

## ▶️ Run the Application

### Start the FastAPI server

```bash
python main.py
```

### Launch the Streamlit interface

```bash
streamlit run streamlit_app.py
```

---

## 📖 How It Works

1. Upload a PDF document.
2. Extract text from the PDF.
3. Split the document into smaller chunks.
4. Generate vector embeddings using OpenAI.
5. Store embeddings in Qdrant.
6. Convert the user's question into an embedding.
7. Retrieve the most relevant document chunks.
8. Send the retrieved context to the LLM.
9. Generate an accurate answer based on the uploaded document.

---

## 📌 Use Cases

* Research Paper Assistant
* Company Knowledge Base
* Educational PDF Chatbot
* Document Search
* Legal Document Analysis
* Policy and Compliance Assistant

---

## 📸 Demo

Upload a PDF document and ask questions such as:

* What is the objective of this document?
* Summarize Chapter 2.
* Explain the main findings.
* What are the key recommendations?

The application retrieves the relevant context from the document before generating the response.

---

## 🔮 Future Enhancements

* Multi-PDF support
* Chat history
* User authentication
* Conversation memory
* Hybrid search
* Support for local LLMs
* Docker deployment
* Cloud deployment on AWS or Azure

---

## 👨‍💻 Author

**Shashank Sai**

GitHub: https://github.com/shashanksai17

LinkedIn: https://www.linkedin.com/in/shashanksai-kotagiri-9254aa327/

---

## 📄 License

This project is intended for educational and learning purposes.


