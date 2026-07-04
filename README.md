# 📚 RAG Book Assistant

A Retrieval-Augmented Generation (RAG) system that lets you upload a PDF and ask questions about its content. It uses LangChain, OpenAI embeddings, ChromaDB as the vector store, and Mistral as the LLM. Includes both a CLI (`main.py`) and a Streamlit web app (`app.py`).

## Features

- 📄 Upload and process PDF documents
- ✂️ Automatic chunking with `RecursiveCharacterTextSplitter`
- 🔎 Vector search using ChromaDB with MMR (Maximal Marginal Relevance) retrieval
- 🧠 OpenAI embeddings for semantic search
- 💬 Answer generation using Mistral (`mistral-small-2506`)
- 🖥️ Both command-line and Streamlit UI interfaces
- 📚 Extra retriever experiments (Arxiv retriever, multi-query retriever, MMR)

## Project Structure

```
RAG Project/
├── app.py                  # Streamlit web app
├── main.py                 # CLI-based RAG chatbot
├── create_database.py      # Script to build the Chroma vector database from a PDF
├── requirements.txt        # Python dependencies
├── .env                    # API keys (NOT committed to git)
├── document_loader/        # Document loading & chunking experiments
│   ├── pdf.py
│   ├── test.py
│   ├── GRU.pdf
│   ├── deeplearning.pdf
│   └── notes.txt
├── retrievers/              # Retriever experiments
│   ├── mmr.py
│   ├── multiquery.py
│   └── arixv.py
└── chroma_db/               # Persisted vector database (generated, not committed)
```

## Prerequisites

- Python 3.10+
- An [OpenAI API key](https://platform.openai.com/api-keys)
- A [Mistral API key](https://console.mistral.ai/)

## Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd "<your-repo-name>"
   ```

2. **Create and activate a virtual environment**

   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS/Linux
   source .venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**

   Create a `.env` file in the project root (use `.env.example` as a reference):

   ```
   OPENAI_API_KEY=your_openai_api_key_here
   MISTRAL_API_KEY=your_mistral_api_key_here
   ```

   ⚠️ Never commit your real `.env` file — it contains secret API keys.

## Usage

### Option 1: Build the vector database first (from a local PDF)

Edit the PDF path in `create_database.py` to point to your document, then run:

```bash
python create_database.py
```

### Option 2: Streamlit App (recommended)

```bash
streamlit run app.py
```

Upload a PDF, click "Create Vector Database", then ask questions in the text box.

### Option 3: CLI Chatbot

Make sure a `chroma_db` folder already exists (via `create_database.py` or the Streamlit app), then run:

```bash
python main.py
```

Type your questions, and type `0` to exit.

## How It Works

1. A PDF is loaded and split into overlapping text chunks.
2. Each chunk is embedded using OpenAI embeddings and stored in a Chroma vector database.
3. When a question is asked, the retriever fetches the most relevant chunks using MMR search.
4. The retrieved context and the question are passed to the Mistral LLM via a prompt template.
5. The LLM answers strictly based on the provided context, or says it couldn't find the answer.

## Tech Stack

- [LangChain](https://www.langchain.com/) — orchestration framework
- [OpenAI](https://platform.openai.com/) — embeddings
- [Mistral AI](https://mistral.ai/) — LLM for answer generation
- [ChromaDB](https://www.trychroma.com/) — vector database
- [Streamlit](https://streamlit.io/) — web UI

## Notes

- The `chroma_db/` folder is generated locally and should not be committed to GitHub (it can get large and is environment-specific).
- The `.venv/` folder should never be committed.
- Update hard-coded local file paths (e.g., in `create_database.py` and `document_loader/test.py`) to match your own machine before running.

## License

This project is open source and available under the MIT License.
