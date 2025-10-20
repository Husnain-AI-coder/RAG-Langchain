# RAG-LangChain

A Retrieval-Augmented Generation (RAG) system built with LangChain and monitored with LangSmith for complete observability.

## Overview

This project implements a PDF-based question-answering system using RAG architecture. It loads PDF documents, chunks them into manageable pieces, creates vector embeddings, and uses OpenAI's GPT models to answer questions based solely on the document content.

## Features

- **PDF Document Processing**: Load and parse PDF files using PyPDFLoader
- **Intelligent Text Splitting**: Recursive character text splitting with configurable chunk size and overlap
- **Vector Search**: FAISS-based similarity search for efficient document retrieval
- **LLM Integration**: OpenAI GPT-4o-mini for response generation
- **Full Observability**: LangSmith tracing for monitoring and debugging the entire pipeline
- **Context-Aware Responses**: Answers are strictly grounded in the provided document context

## Architecture

The system follows this flow:

1. **Document Loading**: PDF is loaded and parsed into text
2. **Text Splitting**: Documents are split into chunks (1000 chars with 150 char overlap)
3. **Embeddings**: Text chunks are converted to vectors using OpenAI's text-embedding-3-small
4. **Vector Store**: FAISS index stores embeddings for fast similarity search
5. **Query Processing**: User questions retrieve relevant chunks and generate answers via LLM

## Prerequisites

- Python 3.12 or higher
- OpenAI API key
- LangSmith API key (for tracing)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Husnain-AI-coder/RAG-Langchain.git
cd rag-langchain
```

2. Install dependencies using uv (recommended) or pip:
```bash
uv sync
```

or

```bash
pip install -e .
```

3. Create a `.env` file in the project root:
```env
OPENAI_API_KEY=your_openai_api_key_here
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=your_langsmith_api_key_here
LANGCHAIN_PROJECT=rag-langchain
```

## Usage

1. Place your PDF file in the project directory

2. Update the `PDF_PATH` variable in `main.py`:
```python
PDF_PATH = "your_document.pdf"
```

3. Run the application:
```bash
python main.py
```

4. Ask questions about your document when prompted

## Project Structure

```
rag-langchain/
├── main.py              # Main application code
├── pyproject.toml       # Project dependencies and metadata
├── .env                 # Environment variables (not in git)
├── .gitignore          # Git ignore rules
├── README.md           # This file
└── statistics.pdf      # Sample PDF (replace with your own)
```

## Configuration

### Text Splitting Parameters

Adjust in the `split_documents` function:
```python
chunk_size=1000        # Size of each text chunk
chunk_overlap=150      # Overlap between chunks
```

### Retrieval Parameters

Modify in the retriever setup:
```python
search_kwargs={"k": 4}  # Number of chunks to retrieve
```

### LLM Model

Change the model in the `ChatOpenAI` initialization:
```python
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)
```

## LangSmith Observability

All key operations are traced with LangSmith:

- `load_pdf`: PDF loading operation
- `split_documents`: Text chunking operation
- `build_vectorstore`: Embedding and indexing operation
- `setup_pipeline`: Overall setup process
- `pdf_rag_query`: Query execution with retrieval and generation

View traces in your LangSmith dashboard to monitor performance, debug issues, and optimize your RAG pipeline.

## Dependencies

- **langchain**: Core LangChain framework
- **langchain-community**: Community integrations (PyPDF, FAISS)
- **langchain-openai**: OpenAI integrations
- **langchain-text-splitters**: Text splitting utilities
- **langsmith**: Observability and tracing
- **faiss-cpu**: Vector similarity search
- **pypdf**: PDF parsing
- **python-dotenv**: Environment variable management

## How It Works

### 1. Document Processing
```python
docs = load_pdf(pdf_path)
splits = split_documents(docs)
```

### 2. Vector Store Creation
```python
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
vectorstore = FAISS.from_documents(splits, embeddings)
```

### 3. RAG Chain
```python
chain = retriever | prompt | llm | StrOutputParser()
answer = chain.invoke(question)
```

## Limitations

- Only supports PDF documents (easily extensible to other formats)
- Requires OpenAI API access
- Answers are limited to document content only
- Single document processing per run

## Troubleshooting

**Issue**: `ImportError` or missing modules
- Solution: Ensure all dependencies are installed: `uv sync` or `pip install -e .`

**Issue**: API key errors
- Solution: Verify your `.env` file contains valid `OPENAI_API_KEY` and `LANGCHAIN_API_KEY`

**Issue**: PDF parsing errors
- Solution: Ensure your PDF is text-based (not scanned images) or contains extractable text

**Issue**: No traces appearing in LangSmith
- Solution: Check `LANGCHAIN_TRACING_V2=true` is set in your `.env` file

## Future Enhancements

- [ ] Support for multiple document formats (DOCX, TXT, HTML)
- [ ] Persistent vector store (save/load FAISS index)
- [ ] Multiple document ingestion
- [ ] Web interface (Streamlit/Gradio)
- [ ] Custom embedding models
- [ ] Query history and session management
- [ ] Improved prompt engineering for better responses

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT license
## Acknowledgments

- Built with [LangChain](https://www.langchain.com/)
- Monitored with [LangSmith](https://www.langsmith.com/)
- Powered by [OpenAI](https://openai.com/)