# Corporate Claim Classification & Verification System

This project is a Hybrid RAG (Retrieval-Augmented Generation) application designed to classify and verify corporate claims. It combines a Vector Database (ChromaDB) and a Knowledge Graph (Neo4j) to provide accurate, context-aware answers with viewable sources.

## Prerequisites

* **Python 3.9+**
* **Neo4j Database**: You must have a local instance running.
    * **URI**: `bolt://localhost:7687`
    * **Auth**: User: `neo4j`, Password: `""` (Empty string)

## Installation & Setup

1.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

2.  **Database Setup:**
    * **Neo4j**: Preload your Knowledge Graph data into your local Neo4j instance.
    * **ChromaDB**: Ensure your vector embeddings are generated and located in the `chroma_path/` directory.

## 🖥️ Usage

### Run the Web Interface (Streamlit)
Launch the interactive dashboard to classify claims and visualize retrieval contexts:

```bash
streamlit run app.py
```

### Features

- Classify Claims: Verify corporate statements against your data.

- Select RAG Method: Choose between KG RAG (Graph-only), DB-RAG (DB-only), or Hybrid RAG (Combined).

- **Transparency:**
    - Graph Context: View the specific sub-graph nodes and relationships used for reasoning.
    - Vector Context: View the text chunks retrieved from the vector database.
