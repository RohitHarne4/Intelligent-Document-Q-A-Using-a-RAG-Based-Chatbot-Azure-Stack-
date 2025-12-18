# RAG-Based Document Question Answering Chatbot

## Overview
This project is a Retrieval-Augmented Generation (RAG) chatbot that allows users to ask natural language questions over PDF and CSV documents. It retrieves relevant document content using semantic search and generates accurate, context-aware answers grounded in the source data.

## Features
- Upload and process PDF and CSV files  
- Text extraction and chunking  
- Semantic search using vector embeddings  
- Document-grounded responses using LLMs  
- Follow-up question handling  
- Simple Streamlit-based UI  

## Tech Stack
- Python  
- Azure OpenAI / GPT models  
- LangChain  
- FAISS (Vector Database)  
- Streamlit  
- Git & GitHub  

## Architecture
1. Document upload (PDF/CSV)  
2. Text extraction and chunking  
3. Embedding generation  
4. Vector storage using FAISS  
5. Relevant chunk retrieval  
6. Answer generation using LLM  

## Installation
```bash
git clone <repository-url>
cd <project-folder>
pip install -r requirements.txt
streamlit run app.py
