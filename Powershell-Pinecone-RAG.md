# PowerShell Pinecone RAG Deployment with LiteDB and Windows Forms

<img width="543" height="486" alt="image" src="https://github.com/user-attachments/assets/c7d180e6-eec7-4f02-a6aa-57fb3ca7fb6b" />


This project implements a **Retrieval-Augmented Generation (RAG)** pipeline entirely in **PowerShell**, integrating vector storage, local content persistence, and an interactive chat interface.

## Technologies 
- PowerShell
- Windows Forms (WinForms) GUI using XAML
- WPF framework
- OpenAI Embeddings
- OpenAI chat completion 
- Pinecone Vector DB



## Features

- **Vector Storage in Pinecone**
  - Text or document chunks are converted into embeddings.
  - Embeddings are stored in an online **Pinecone vector database** for fast semantic search and retrieval.

- **Local Content Storage with LiteDB**
  - Original content chunks are stored locally in **LiteDB**, a lightweight, embedded NoSQL database.
  - Ensures persistent storage of source material for reference, offline analysis, or auditing.

- **Chat Agent Integration**
  - A **ChatGPT-based agent** consumes vector search results from Pinecone and generates human-like responses.
  - Combines retrieval of relevant chunks with generative AI for context-aware answers.

- **Windows Forms Frontend**
  - Users interact with the agent through a **Windows Forms GUI** built in PowerShell.
  - Provides easy input of queries and displays responses in real time.

## Workflow

1. Documents → Chunked → Embeddings → Pinecone
2. Queries → Vector Search → Retrieved Chunks → Chat Agent → User Output

## Key Technologies

- **PowerShell**: Orchestrates the pipeline, handles API calls, and integrates database operations.
- **Pinecone**: Managed vector database for scalable semantic search.
- **LiteDB**: Local persistence layer for document content.
- **ChatGPT API**: Generative model for natural language responses.
- **Windows Forms**: Frontend GUI for interactive querying.

## Use Case

Provides a self-contained, easy-to-deploy RAG system for knowledge bases, documentation assistants, or any scenario where querying text content with AI-enhanced retrieval is needed — all without Python or cloud-heavy frameworks.
