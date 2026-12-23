# RAG Document Assistant

An AI-powered document assistant that uses **Retrieval-Augmented Generation (RAG)** to help users extract information, explore content, and ask questions about uploaded files.

Built with Python, LangChain, Sentence Transformers, ChromaDB, Google Gemini, and Gradio, the application combines semantic search with Large Language Models to generate context-aware responses grounded in the provided content.

## Key Features

- **Document Processing:** Upload and process PDF and TXT documents.
- **Image Support:** Process uploaded images to extract and understand their content.
- **Text Extraction:** Extract relevant information from uploaded files.
- **Text Chunking:** Divide extracted text into smaller chunks for efficient retrieval.
- **Embedding Generation:** Convert text into numerical representations using Sentence Transformers.
- **Vector Database:** Store and retrieve embeddings using ChromaDB.
- **Semantic Search:** Find relevant information based on the meaning of user questions.
- **AI-Powered Responses:** Use Google Gemini to generate answers based on retrieved context.
- **Interactive Interface:** Interact with documents through a Gradio interface.
- **Context-Aware Responses:** Handle questions that are unrelated to the uploaded content or cannot be answered using the available context.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| LangChain | RAG workflow integration |
| Sentence Transformers | Text embeddings |
| ChromaDB | Vector storage and retrieval |
| Google Gemini API | AI-powered response generation |
| PyMuPDF | PDF text extraction |
| Gradio | Interactive user interface |
| Google Colab | Development and execution environment |

## How It Works

The application follows a Retrieval-Augmented Generation pipeline:

1. **File Upload:** Users upload supported documents or images.
2. **Content Extraction:** The application extracts relevant information from the uploaded files.
3. **Text Chunking:** Extracted text is divided into smaller chunks.
4. **Embedding Generation:** Sentence Transformers converts text chunks into vector representations.
5. **Vector Storage:** ChromaDB stores the embeddings and their corresponding content.
6. **Semantic Retrieval:** When a user asks a question, the system searches for relevant information using semantic similarity.
7. **Answer Generation:** The retrieved context is passed to Google Gemini to generate a relevant response.

## RAG Architecture

```text
       File Upload
            |
            v
     Content Extraction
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
      User Question
            |
            v
     Query Embedding
            |
            v
    Semantic Retrieval
            |
            v
   Relevant Information
            |
            v
      Google Gemini
            |
            v
     Generated Answer
```

## Project Structure

```text
RAG_Asistant_Updated/
│
├── RAG_Document_Assistant_UPDATED.ipynb
├── rag_test_document.txt
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation and Usage

This project was developed and tested using Google Colab.

### 1. Clone the Repository

```bash
git clone https://github.com/Engineer-ZainabTaleb/RAG_Asistant_Updated.git
```

### 2. Open the Notebook

Open `RAG_Document_Assistant_UPDATED.ipynb` using Google Colab.

### 3. Install Dependencies

Run the notebook's dependency installation cells or install the required packages using:

```bash
pip install -r requirements.txt
```

### 4. Configure the Gemini API Key

The application requires a Google Gemini API key.

In Google Colab:

1. Open the Secrets panel.
2. Create a secret named `GEMINI_API_KEY`.
3. Add your API key.
4. Grant the notebook permission to access it.

**Never upload API keys or credentials to GitHub.**

### 5. Run the Application

Execute the notebook cells in order to initialize the processing pipeline and launch the Gradio interface.

### 6. Interact with Your Files

- Upload a supported file.
- Allow the application to process its content.
- Ask questions about the uploaded information.
- Review the generated responses.

## Testing

The project includes a sample test document that can be used to evaluate the retrieval and response-generation process.

Testing scenarios include:

- Questions directly answered in the uploaded document.
- Questions requiring information from different sections.
- Questions unrelated to the uploaded content.
- Questions with insufficient supporting context.
- Testing document and image content processing.

## Limitations

- Response quality depends on the quality of the uploaded content.
- Retrieval accuracy depends on chunking and embedding quality.
- Large files may require additional processing resources.
- Gemini-generated responses may occasionally contain inaccuracies.
- The application requires an active connection to the Gemini API.

## Future Improvements

- Improve retrieval accuracy and relevance.
- Support additional file formats.
- Enhance document and image understanding.
- Add video content analysis and summarization.
- Implement conversation history and follow-up questions.
- Include source references in generated answers.
- Explore retrieval evaluation and optimization techniques.

## Author

**Zainab Taleb**

- GitHub: https://github.com/Engineer-ZainabTaleb
- LinkedIn: https://linkedin.com/in/zainab-taleb22/
