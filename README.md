# 🎓 Question Bank Retrieval System using RAG

## 📌 Project Description

The **Question Bank Retrieval System using Retrieval-Augmented Generation (RAG)** is an AI-powered application designed to retrieve relevant questions from academic documents.

The system uses semantic search and Large Language Models (LLMs) to understand user queries and retrieve contextually relevant information from an uploaded question bank.

It aims to make searching and retrieving academic questions faster, easier, and more efficient.

## 🎯 Objectives

- To develop an AI-powered question retrieval system.
- To extract information from academic documents.
- To implement Retrieval-Augmented Generation (RAG).
- To retrieve relevant questions using semantic similarity.
- To reduce manual searching through large question banks.

## ✨ Key Features

- 📄 Upload academic documents.
- 🔍 Extract text from uploaded documents.
- 🧠 Generate embeddings for semantic search.
- 📚 Store and retrieve document information using FAISS.
- 🤖 Use LLMs to generate context-aware responses.
- ⚡ Retrieve relevant questions based on user queries.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | User interface |
| FAISS | Vector database and similarity search |
| Sentence Transformers | Text embeddings |
| Groq API | Large Language Model integration |
| PyPDF | PDF text extraction |
| Pandas | Data processing |
| Python-docx | Word document processing |

## 🏗️ System Architecture

```text
       Academic Documents
               |
               v
         Document Upload
               |
               v
        Text Extraction
               |
               v
        Text Processing
               |
               v
       Embedding Generation
               |
               v
       FAISS Vector Storage
               |
               v
         User Query
               |
               v
        Semantic Search
               |
               v
      Relevant Information
               |
               v
       Groq LLM Processing
               |
               v
        Generated Response
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd question_bank_retrival_system_RAG
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure API Key

Create a `.env` file and configure your Groq API key.

```text
GROQ_API_KEY=your_api_key_here
```

Never upload your actual API key to GitHub.

## ▶️ Running the Application

Run the Streamlit application using:

```bash
streamlit run app.py
```

Replace `app.py` with your actual application entry-point filename if it is different.

## 🔮 Future Enhancements

- Support for multiple document formats.
- Improved duplicate question detection.
- Advanced question categorization.
- Question difficulty classification.
- Improved retrieval accuracy.
- User authentication and history management.
- Export retrieved questions into PDF and Word formats.

## 👨‍💻 Project Information

**Project Name:** Question Bank Retrieval System using RAG

**Project Type:** MCA Academic Project

**Domain:** Artificial Intelligence and Machine Learning

**Core Concept:** Retrieval-Augmented Generation (RAG)

## 📜 License

This project is developed for academic and educational purposes.
