<<<<<<< HEAD
# RAG Document Assistant

An AI-powered document question-answering application built using **Python, LangChain, Sentence Transformers, ChromaDB, and Google Gemini**.

The application allows users to upload PDF and TXT documents, retrieve relevant information through semantic search, and generate context-aware answers using Retrieval-Augmented Generation (RAG).

The goal is to provide document-grounded responses by combining vector-based information retrieval with Large Language Models.

## Key Features

- **Document Upload:** Support for PDF and TXT files.
- **Text Extraction:** Extract content from uploaded documents using PyMuPDF.
- **Text Chunking:** Split extracted text into smaller, manageable chunks.
- **Embedding Generation:** Convert text chunks into numerical representations using Sentence Transformers.
- **Vector Storage:** Store document embeddings and associated text in ChromaDB.
- **Semantic Search:** Retrieve relevant document chunks based on user questions.
- **LLM Integration:** Use Google Gemini to generate answers using retrieved context.
- **Interactive Interface:** Provide a conversational interface through Gradio.
- **Out-of-Context Handling:** Handle questions that cannot be answered using the available document context.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Sentence Transformers | Text embedding generation |
| ChromaDB | Vector storage and retrieval |
| Google Gemini | Context-based answer generation |
| PyMuPDF | PDF text extraction |
| Gradio | Interactive user interface |
| Google Colab | Development environment |

## How It Works

The application follows a Retrieval-Augmented Generation pipeline.

### 1. Document Upload

Users upload PDF or TXT documents through the Gradio interface.

### 2. Text Extraction

The application extracts text from the uploaded documents using PyMuPDF for PDF files and text reading for TXT files.

### 3. Text Chunking

Extracted text is divided into smaller chunks to make information retrieval more efficient.

### 4. Embedding Generation

Sentence Transformers converts each text chunk into a numerical vector representation.

### 5. Vector Storage

ChromaDB stores the generated embeddings alongside their corresponding text chunks.

### 6. Semantic Retrieval

When a user submits a question, the system generates a query embedding and searches ChromaDB for semantically relevant document chunks.

### 7. Answer Generation

The retrieved context is provided to Google Gemini, which generates a response based on the available document information.

The application also handles questions that cannot be answered from the retrieved context.

## RAG Pipeline

```text
        User Uploads Document
                 |
                 v
          Text Extraction
                 |
                 v
           Text Chunking
                 |
                 v
        Embedding Generation
                 |
                 v
           ChromaDB Storage
                 |
                 |
        User Asks a Question
                 |
                 v
        Query Embedding
                 |
                 v
         Semantic Retrieval
                 |
                 v
       Relevant Document Chunks
                 |
                 v
          Google Gemini
                 |
                 v
          Generated Answer
```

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

This project was developed using Google Colab.

### 1. Clone the Repository

```bash
git clone https://github.com/Engineer-ZainabTaleb/RAG-Document-Assistant.git
```

### 2. Open the Notebook

Open `RAG_Document_Assistant.ipynb` using Google Colab.

### 3. Install Dependencies

Run the notebook cells responsible for installing the required dependencies, or install them using:

```bash
pip install -r requirements.txt
```

### 4. Configure the Gemini API Key

The application requires a Google Gemini API key.

In Google Colab:

1. Open the Secrets panel.
2. Add a secret named `GEMINI_API_KEY`.
3. Store your API key securely.
4. Grant the notebook access to the secret.

Never upload API keys or credentials to GitHub.

### 5. Run the Application

Execute the notebook cells in order to initialize the RAG pipeline and launch the Gradio interface.

### 6. Upload and Ask Questions

- Upload a PDF or TXT document.
- Wait for the document processing and indexing steps.
- Submit questions about the document.
- Review the generated answers.

## Testing

The repository includes `rag_test_document.txt`, a sample document covering topics related to Artificial Intelligence.

It can be used to test questions about:

- Artificial Intelligence.
- Machine Learning.
- Deep Learning.
- Natural Language Processing.
- Retrieval-Augmented Generation.

Additional testing scenarios include:

- Questions directly answered in the document.
- Questions requiring information from different document sections.
- Questions unrelated to the uploaded document.
- Unsupported questions where relevant context cannot be retrieved.

## Limitations

- Answer quality depends on document quality and the relevance of retrieved chunks.
- Large documents may require additional processing and memory.
- Semantic retrieval may not always identify the most relevant information.
- Gemini-generated responses may still contain inaccuracies.
- The application depends on an external Gemini API connection.

## Future Improvements

- Improve retrieval accuracy through chunking and retrieval optimization.
- Support multiple document uploads and collections.
- Add conversation history for follow-up questions.
- Implement document summarization.
- Add source references to generated answers.
- Experiment with retrieval evaluation techniques.

## Author

**Zainab Taleb**

- [GitHub](https://github.com/Engineer-ZainabTaleb)
- [LinkedIn](https://linkedin.com/in/zainab-taleb22/)
=======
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
2. Run
>>>>>>> b7aee23 (Update RAG Document Assistant notebook)
