
# AI Customer Support Agent

An AI-powered customer support agent built using Python, Llama 3.2, LangChain, LangGraph, and ChromaDB. The system automates customer query classification, sentiment analysis, knowledge retrieval, response generation, and human escalation.

## Project Overview

This project uses Large Language Models (LLMs) and Retrieval-Augmented Generation (RAG) to generate contextual customer support responses based on a knowledge base.

## Architecture

1. **Query Classification:** Categorizes customer queries into Technical, Billing, or General.
2. **Sentiment Analysis:** Identifies customer sentiment as Positive, Neutral, or Negative.
3. **Knowledge Retrieval:** Retrieves relevant support documents using semantic similarity search.
4. **Response Generation:** Uses Llama 3.2 to generate contextual responses based on retrieved information.
5. **Human Escalation:** Flags negative-sentiment cases for potential human support.

## Tech Stack

- **Programming Language:** Python
- **LLM:** Llama 3.2
- **LLM Runtime:** Ollama
- **Frameworks:** LangChain, LangGraph
- **Embedding Model:** Nomic Embed Text
- **Vector Database:** ChromaDB
- **Architecture:** Retrieval-Augmented Generation (RAG)
- **Development Environment:** Jupyter Notebook, Anaconda

## How It Works

The customer query is processed through a LangGraph workflow. The system classifies the query, analyzes sentiment, retrieves relevant documents from ChromaDB, and generates a response using Llama 3.2. It also flags cases that may require human intervention.

## Setup and Installation

### Prerequisites

- Python 3.11+
- Anaconda or Python environment
- Ollama

### Install Ollama Models

```bash
ollama pull llama3.2
ollama pull nomic-embed-text
```

### Install Python Dependencies

```bash
pip install langchain langchain-ollama langchain-chroma langgraph jupyter
```

### Run the Project

1. Clone this repository.
2. Start Ollama.
3. Ensure the required models are downloaded.
4. Open `Customer-Support-Agent.ipynb` in Jupyter Notebook.
5. Execute the notebook cells sequentially.

## Project Status

Core workflow implemented and tested locally.

## Author

Akshat Patidar
