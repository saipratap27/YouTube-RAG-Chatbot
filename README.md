# YouTube RAG Chatbot

An AI-powered chatbot that answers questions based on YouTube video transcripts using Retrieval-Augmented Generation (RAG), LangChain, Groq, Hugging Face embeddings, and FAISS.

Instead of relying only on an LLM's general knowledge, this chatbot retrieves relevant information from a video's transcript and generates answers grounded in that context.

## Project Overview

The YouTube RAG Chatbot allows users to ask questions about a YouTube video's content and receive context-aware answers.

The application follows a Retrieval-Augmented Generation (RAG) pipeline:

1. Extract the YouTube video transcript.
2. Split the transcript into smaller text chunks.
3. Generate embeddings using Hugging Face.
4. Store embeddings in a FAISS vector database.
5. Retrieve relevant chunks based on the user's question.
6. Pass the retrieved context to the Groq LLM.
7. Generate an answer using LangChain.

## Architecture

```mermaid
flowchart TD
    A["YouTube Video"] --> B["Transcript Extraction"]
    B --> C["Text Splitting"]
    C --> D["Hugging Face Embeddings"]
    D --> E["FAISS Vector Store"]

    F["User Question"] --> G["Retriever"]
    E --> G
    G --> H["Relevant Transcript Chunks"]
    H --> I["Prompt Template"]
    F --> I
    I --> J["Groq LLM"]
    J --> K["Generated Answer"]
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| LangChain | RAG pipeline and chain orchestration |
| Groq | LLM-based answer generation |
| OpenAI GPT-OSS 120B (via Groq) | Language model |
| Hugging Face | Text embedding generation |
| all-MiniLM-L6-v2 | Embedding model |
| FAISS | Vector storage and similarity search |
| Google Colab | Development environment |
| YouTube Transcript API | Transcript extraction |

## Key Features

- YouTube transcript-based question answering.
- Automatic text splitting using RecursiveCharacterTextSplitter.
- Semantic embeddings using Hugging Face.
- Vector similarity search using FAISS.
- Context-aware answer generation using Groq.
- LangChain RunnableParallel pipeline.
- Prompt-based answer grounding.
- Configurable retrieval using top-k results.

## Project Workflow

### 1. Transcript Extraction
Extracted the transcript from a YouTube video and loaded it into the application.

### 2. Text Splitting
Used RecursiveCharacterTextSplitter to divide the transcript into smaller chunks for efficient retrieval.

### 3. Embedding Generation
Generated vector embeddings using the Hugging Face model:

`sentence-transformers/all-MiniLM-L6-v2`

### 4. Vector Storage
Stored the generated embeddings in a FAISS vector store.

### 5. Information Retrieval
Used a similarity-based retriever to identify relevant transcript chunks for a user's question.

### 6. Answer Generation
Integrated Groq's LLM with LangChain to generate answers using the retrieved transcript context.

## Example Questions and Outputs

**Question 1:** How do transformers work?

**Sample Output:** Transformers use an attention mechanism to understand relationships between tokens in a sequence. This helps the model process contextual information and capture dependencies between words.

**Question 2:** How does reinforcement learning with human feedback improve language models?

**Sample Output:** Human reviewers provide feedback on model responses. This feedback helps guide the model toward generating more helpful and appropriate answers.

**Question 3:** Is a topic discussed in the video?

**Sample Question:** Is the attention mechanism discussed in this video?

**Expected Behaviour:** The chatbot searches the transcript for relevant information and responds based on the retrieved context. If the available context is insufficient, it responds that it does not know.

*Note: These are illustrative examples of the chatbot's intended behaviour. Actual answers depend on the video transcript and retrieved chunks.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/saipratap27/YouTube-RAG-Chatbot.git
cd YouTube-RAG-Chatbot
```

### 2. Install Dependencies

```bash
pip install youtube-transcript-api langchain-text-splitters langchain-groq langchain-community langchain-core langchain-huggingface faiss-cpu sentence-transformers
```

### 3. Configure Groq API Key

Create a Groq API key and securely provide it when prompted in the notebook.

```python
import os
from getpass import getpass

os.environ["GROQ_API_KEY"] = getpass("Enter your Groq API key: ")
```

Never upload your actual API key to GitHub.

### 4. Run the Notebook

Open `rag_using_langchain.ipynb` in Google Colab or Jupyter Notebook.

Run the notebook cells in sequence to build and test the RAG chatbot.

## Repository Structure

```text
YouTube-RAG-Chatbot/
│
├── rag_using_langchain.ipynb
└── README.md
```

## Future Improvements

- Streamlit or React-based chatbot interface.
- RAG evaluation using Ragas.
- LangSmith tracing and monitoring.
- Query rewriting and multi-query retrieval.
- Hybrid search and reranking.
- Contextual compression.
- Answer citations and source references.
- Improved retrieval accuracy.

## Learning Outcomes

- Understanding Retrieval-Augmented Generation.
- Working with embeddings and vector databases.
- Building retrieval pipelines using LangChain.
- Integrating Groq LLMs.
- Implementing semantic similarity search.
- Connecting retrieval and generation into an end-to-end application.

## Author

**Sai Pratap Reddy Neelakanti**

GitHub: https://github.com/saipratap27

Project Repository: https://github.com/saipratap27/YouTube-RAG-Chatbot
