# RAG-Powered Q&A System using Gemini (Free Tier)

This project implements a **Retrieval-Augmented Generation (RAG)** question–answering system using **my own PDF documents** as the knowledge base.

The system uses:
- **Google Gemini (free tier)** for both embeddings and generation
- **LangChain** for orchestration
- **ChromaDB** as the vector database

The notebook demonstrates all required steps: loading, chunking, embedding, retrieval testing, RAG chaining, and evaluation.

---

## 📂 Project Structure

```text
.
├── rag_assignment.ipynb        # Main Jupyter notebook
├── data/                       # Knowledge base (4 PDF files)
│   ├── doc1.pdf
│   ├── doc2.pdf
│   ├── doc3.pdf
│   └── doc4.pdf
├── requirements.txt            # Python dependencies
├── README.md                   # This file
└── .env                        # API key (NOT committed)
