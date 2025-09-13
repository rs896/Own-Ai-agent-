# Own-Ai-agent-

# Athena: An Enterprise-Ready Document Q&A AI Agent

**Athena** is a powerful, enterprise-grade prototype for a multi-document Question & Answering system. It leverages Google's Gemini 1.5 Pro, a state-of-the-art multi-modal Large Language Model, to provide high-fidelity content extraction and intelligent querying capabilities.

This agent uses a Retrieval-Augmented Generation (RAG) pipeline and includes function-calling capabilities to interact with external APIs like Arxiv.

---

### ✨ Features

-   **📄 Multi-Modal Document Ingestion:** Processes PDFs by analyzing page images, accurately extracting text, tables (in Markdown), and preserving complex layouts.
-   **🧠 Intelligent Q&A:** Answers user questions based on the content of the ingested documents.
-   **📊 Specific Data Extraction:** Pulls out specific data points like evaluation scores (e.g., accuracy, $F1$-score) from research papers.
-   **📝 On-Demand Summarization:** Summarizes entire documents or specific sections (e.g., "Summarize the methodology").
-   **🔎 External API Integration:** Uses function calling to search the Arxiv API for academic papers based on user descriptions.
-   **💻 User-Friendly Interface:** Built with Streamlit for easy interaction and demonstration.

### 🏛️ Architecture

The system is built on a modern RAG architecture:

```mermaid
graph TD
    subgraph User Interface
        UI[Streamlit Web App]
    end

    subgraph AI Agent Core
        Agent[Orchestrator Logic]
        LLM_API[Gemini 1.5 Pro API]
        FuncCall[Function Calling Module]
    end

    subgraph Data Plane
        Ingestion[Document Ingestion Pipeline]
        VectorDB[Vector Database (ChromaDB)]
        PDFs[PDF Documents]
    end

    subgraph External Tools
        Arxiv[Arxiv API]
    end

    UI -- User Query --> Agent
    Agent -- Retrieves Context --> VectorDB
    Agent -- Processes Query --> LLM_API
    Agent -- Decides to Call Function --> FuncCall
    FuncCall -- Calls --> Arxiv
    Arxiv -- Returns Info --> FuncCall
    FuncCall -- Returns Result to --> Agent
    LLM_API -- Generates Answer --> Agent
    Agent -- Sends Answer --> UI
    Ingestion -- Reads & Chunks --> PDFs
    Ingestion -- Stores in --> VectorDB
```

---

### 🚀 Getting Started

Follow these steps to set up and run the project locally.

#### 1. Prerequisites

-   Python 3.9+
-   Git

#### 2. Clone the Repository

```bash
git clone <your-github-repo-url>
cd enterprise_ai_agent
```

#### 3. Set Up a Virtual Environment

```bash
# For macOS/Linux
python3 -m venv venv
source venv/bin/activate

# For Windows
python -m venv venv
.\venv\Scripts\activate
```

#### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

#### 5. Configure API Keys

You need a Google Gemini API key.

```bash
# Copy the example .env file
cp .env.example .env
```

Now, open the `.env` file and add your Google API key:

```env
GOOGLE_API_KEY="YOUR_GEMINI_API_KEY_HERE"
```

---

### 🏃‍♀️ How to Run

#### Step 1: Add Your Documents

Place the PDF files you want to query inside the `papers/` directory.

#### Step 2: Run the Ingestion Pipeline

This process reads your PDFs, extracts the content using the multi-modal LLM, and builds the local vector database. You only need to run this once, or whenever you add/change the documents.

```bash
python -m agent_core.ingestion
```

#### Step 3: Launch the Web Application

Start the Streamlit app to begin interacting with your AI agent.

```bash
streamlit run app.py
```

Navigate to the URL provided (usually `http://localhost:8501`) in your browser and start asking questions!

### 💡 Example Usage

-   **Direct Lookup:** "What is the conclusion of the paper 'Attention is All You Need'?"
-   **Summarization:** "Summarize the methodology section from the diffusion models paper."
-   **Specific Extraction:** "What are the BLEU scores reported in the paper about machine translation?"
-   **Function Calling:** "Find me some recent papers on Retrieval-Augmented Generation."

---

### 🔧 Built With

-   **LLM:** Google Gemini 1.5 Pro
-   **Framework:** LangChain
-   **Vector Store:** ChromaDB (for local prototyping)
-   **Web UI:** Streamlit
-   **APIs:** Arxiv

