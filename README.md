# RAG Document Assistant

## Project Overview

The **RAG Document Assistant** is an AI-powered application that allows users to upload PDF or TXT documents and ask questions about their content.

It uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from uploaded documents and generate answers using Google's Gemini model.

The goal is to provide accurate, document-based answers while reducing the risk of generating unsupported information.

## Features

- Upload PDF and TXT documents.
- Extract and process document text.
- Split documents into smaller text chunks.
- Generate embeddings using Sentence Transformers.
- Store and retrieve document embeddings using ChromaDB.
- Search for relevant information using semantic similarity.
- Generate answers using the Google Gemini API.
- Ask questions and receive answers through an interactive Gradio interface.
- Handle questions that cannot be answered from the uploaded document.

## Technologies Used

- Python
- Google Colab
- PyMuPDF
- Sentence Transformers
- ChromaDB
- Google Gemini API
- Gradio

## How It Works

1. **Document Upload:** The user uploads a PDF or TXT document.
2. **Text Extraction:** The application extracts text from the document.
3. **Text Chunking:** The extracted text is divided into smaller chunks.
4. **Embedding Generation:** Sentence Transformers converts each chunk into a numerical vector.
5. **Vector Storage:** ChromaDB stores the embeddings and their corresponding text.
6. **Information Retrieval:** When the user asks a question, the system searches for the most relevant chunks.
7. **Answer Generation:** Gemini uses the retrieved context to generate an answer based on the document.

## Project Structure

```text
RAG-Document-Assistant/
│
├── RAG_Document_Assistant.ipynb
├── rag_test_document.txt
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation and Usage

This project was developed in Google Colab.

1. Open `RAG_Document_Assistant.ipynb` in Google Colab.
2. Run the notebook cells in order.
3. Configure your `GEMINI_API_KEY` using Google Colab Secrets.
4. Launch the Gradio interface.
5. Upload a PDF or TXT document.
6. Ask questions about the uploaded document.

## Testing

The repository includes `rag_test_document.txt`, a sample document about Artificial Intelligence.

You can upload this file to test the assistant with questions about AI, Machine Learning, Deep Learning, NLP, RAG, and other related topics.

## Future Improvements

- Improve retrieval accuracy.
- Support larger documents.
- Add conversation history.
- Improve document summarization.
- Support multiple document uploads.

## Author

**Zainab Taleb**

