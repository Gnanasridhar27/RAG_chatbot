# AI-Powered PDF Question Answering Chatbot using RAG

## 📌 Project Overview

This project is an AI-powered PDF Question Answering Chatbot developed using Retrieval-Augmented Generation (RAG).

Users can upload PDF documents and ask questions about their content. The system retrieves relevant information from the document and uses Google Gemini AI to generate context-based answers.

## 🎯 Features

- Upload and process PDF documents.
- Extract and split PDF text into smaller chunks.
- Generate text embeddings using Sentence Transformers.
- Store and retrieve document information using FAISS.
- Perform similarity-based document search.
- Generate answers using Google Gemini AI.
- Interactive chatbot interface using Gradio.

## 📚 Sample PDF Document

The sample PDF is a Tech Interview MCQ Bank containing **900 multiple-choice questions** across six topics:

1. Frontend with React – 150 MCQs
2. Backend with Node.js – 150 MCQs
3. DevOps – 150 MCQs
4. GenAI and Prompt Engineering – 150 MCQs
5. Retrieval-Augmented Generation (RAG) – 150 MCQs
6. AI Agents – 150 MCQs

The chatbot can answer questions using information retrieved from this PDF.

## 🛠️ Technologies Used

- Python
- LangChain
- Google Gemini AI
- Hugging Face Sentence Transformers
- FAISS
- PyPDF
- Gradio

## ⚙️ Installation

Install the required packages:

```bash
pip install langchain langchain-community langchain-text-splitters sentence-transformers faiss-cpu pypdf google-genai gradio
```

## 🔑 API Configuration

1. Get a Google Gemini API key.
2. Configure the API key securely.
3. Never upload your private API key to GitHub.

## ▶️ How to Run

1. Clone this repository.
2. Install the required packages.
3. Configure your Google Gemini API key.
4. Run the Python application:

```bash
python rag_chatbot.py
```

5. Upload a PDF document.
6. Enter your question.
7. View the AI-generated answer.

**Note:** The uploaded PDF is processed to create embeddings and a FAISS vector database before answering the question.

## 🔍 How It Works

1. PDF Loading – Extracts text using PyPDFLoader.
2. Text Chunking – Splits documents into smaller chunks.
3. Embedding Generation – Converts text into numerical vectors.
4. Vector Storage – Stores embeddings using FAISS.
5. Similarity Search – Retrieves the three most relevant document chunks.
6. AI Response – Google Gemini generates an answer using the retrieved context.

## 📂 Project Structure

```text
AI-PDF-RAG-Chatbot/
│
├── rag_chatbot.py
├── MCQ_Bank_React_Node_DevOps_GenAI_RAG_Agents.pdf
├── requirements.txt
└── README.md
```

## 👨‍💻 Author

**Gnanasridhar N**

## 📄 License

For educational and learning purposes.
