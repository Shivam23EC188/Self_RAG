# Self-RAG: Self-Reflective Retrieval-Augmented Generation

## Overview

This project implements a **Self-RAG (Self-Reflective Retrieval-Augmented Generation)** system using LangGraph, LangChain, FAISS, and Groq LLMs.

Unlike traditional RAG systems that always retrieve documents and generate answers, this implementation introduces multiple self-reflection mechanisms to improve retrieval quality, answer reliability, and response relevance.

The system intelligently decides whether retrieval is required, evaluates retrieved documents, verifies generated answers against the source context, and rewrites retrieval queries when necessary.

The project uses company-related PDF documents as its knowledge base to answer domain-specific questions.

## Key Features

- **Adaptive Retrieval:** Determines whether a question requires document retrieval or can be answered using general knowledge.
- **Semantic Search:** Uses HuggingFace embeddings and FAISS for similarity-based document retrieval.
- **Document Relevance Filtering:** Evaluates retrieved documents before passing them to the generation stage.
- **Grounding Verification (IsSUP):** Checks whether generated answers are fully supported by the retrieved context.
- **Answer Revision:** Revises answers containing unsupported information using direct evidence from the source documents.
- **Answer Usefulness Evaluation (IsUSE):** Evaluates whether the generated answer actually addresses the user's question.
- **Query Rewriting:** Rewrites retrieval queries when the generated answer is not useful, improving subsequent retrieval attempts.
- **Conditional Workflow:** Uses LangGraph to orchestrate the entire process through conditional routing and feedback loops.

## Architecture

The system follows a multi-stage workflow:

1. **Retrieval Decision**
   - An LLM determines whether document retrieval is necessary.
   - General questions are answered directly.
   - Company-specific questions proceed to retrieval.

2. **Document Retrieval**
   - Loads company PDF documents.
   - Splits documents into chunks.
   - Generates embeddings using HuggingFace.
   - Stores and retrieves relevant chunks using FAISS.

3. **Relevance Filtering**
   - Evaluates retrieved documents for topical relevance.
   - Filters out irrelevant documents.
   - Proceeds to answer generation if relevant documents are available.

4. **Answer Generation**
   - Generates an answer using the retrieved document context.

5. **IsSUP – Support Verification**
   - Evaluates whether the generated answer is fully supported by the retrieved context.
   - Identifies unsupported claims or interpretations.
   - Sends partially supported answers for revision.
   - Uses a revision loop to improve grounding.

6. **IsUSE – Usefulness Evaluation**
   - Evaluates whether the answer actually addresses the original question.
   - Accepts useful answers.
   - Sends unhelpful answers for query rewriting.

7. **Query Rewriting**
   - Rewrites the original question into a retrieval-optimized query.
   - Performs retrieval again using the rewritten query.
   - Repeats the evaluation process within a configured retry limit.

8. **Final Response**
   - Returns the evaluated answer.
   - Returns a fallback response when a useful answer cannot be generated.

## Workflow Diagram

```text
                 User Question
                       |
                       v
              Retrieval Decision
                       |
              +--------+--------+
              |                 |
          No Retrieval      Retrieval Needed
              |                 |
              v                 v
        Direct Answer       FAISS Retrieval
              |                 |
              |                 v
              |          Relevance Filtering
              |                 |
              |          +------+------+
              |          |             |
              |      Relevant      Not Relevant
              |          |             |
              |          v             v
              |     Answer Generation  No Answer
              |          |
              |          v
              |     IsSUP Verification
              |          |
              |     +----+----+
              |     |         |
              |  Supported  Unsupported
              |     |         |
              |     v         v
              |   IsUSE    Revise Answer
              |     |         |
              |     |         +----> IsSUP
              |     |
              |  +--+---------+
              |  |            |
              | Useful    Not Useful
              |  |            |
              |  v            v
              | END       Query Rewrite
              |               |
              |               v
              |          FAISS Retrieval
              |               |
              +---------------+
                       |
                       v
                  Final Answer
```

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM integration and document processing |
| LangGraph | Workflow orchestration and conditional routing |
| Groq | LLM inference |
| FAISS | Vector storage and similarity search |
| HuggingFace | Text embedding generation |
| Pydantic | Structured LLM outputs |
| PyPDFLoader | PDF document loading |
| RecursiveCharacterTextSplitter | Document chunking |
| python-dotenv | Environment variable management |

### Models Used

**LLM:** `openai/gpt-oss-120b` (through Groq)

**Embedding Model:** `sentence-transformers/all-MiniLM-L6-v2`

## Project Structure

```text
Self-RAG/
│
├── 1_selfRAG.py
│
├── DSwithBappy_Company_Policies.pdf
├── DSwithBappy_Company_Profile.pdf
├── DSwithBappy_Product_and_Pricing.pdf
│
├── src/
│   └── self_rag/
│       └── __init__.py
│
├── .env
├── .gitignore
├── .python-version
├── pyproject.toml
├── requirements.txt
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Shivam23EC188/Self-RAG.git
```

```bash
cd Self-RAG
```

### 2. Create a Virtual Environment

This project uses `uv` for Python environment and dependency management.

```bash
uv venv
```

Activate the environment in Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
uv pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory.

Add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Never commit your `.env` file or expose your API keys publicly.

### 5. Run the Project

```bash
python 1_selfRAG.py
```

The script executes the LangGraph workflow and prints:

- Original question
- Retrieval decision
- Retrieval and rewrite attempts
- Number of retrieved documents
- Number of relevant documents
- Support verification result
- Supporting evidence
- Usefulness evaluation
- Final generated answer

## Configuration

The following parameters can be adjusted to experiment with the retrieval and evaluation pipeline.

| Parameter | Current Value | Purpose |
|---|---:|---|
| Chunk Size | 600 | Number of characters per document chunk |
| Chunk Overlap | 150 | Overlapping characters between chunks |
| Top K | 4 | Number of documents retrieved |
| Temperature | 0 | Controls LLM response randomness |
| Maximum Support Retries | 10 | Maximum answer revision attempts |
| Maximum Rewrite Attempts | 3 | Maximum retrieval query rewrites |
| Recursion Limit | 80 | LangGraph execution recursion limit |

## Future Improvements

- Implement a web-based interface using Streamlit or FastAPI.
- Add source citations and page-level references to final answers.
- Experiment with different embedding models and retrieval strategies.
- Introduce hybrid search combining semantic and keyword retrieval.
- Implement evaluation metrics to measure retrieval accuracy and answer faithfulness.
- Add conversation memory for multi-turn interactions.
- Experiment with additional RAG architectures and self-correction strategies.

## Learning Objectives

This project explores several advanced RAG concepts:

- Adaptive Retrieval
- Semantic Search
- Retrieval Relevance Evaluation
- Grounded Answer Generation
- Self-Reflection
- Answer Faithfulness Verification
- Iterative Answer Refinement
- Query Rewriting
- Conditional Graph Execution using LangGraph

---

**Project:** Self-RAG Implementation  
**Domain:** Advanced Retrieval-Augmented Generation  
**Framework:** LangChain + LangGraph  
**LLM Provider:** Groq