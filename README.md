YouTube Transcript RAG System
A high-performance Retrieval-Augmented Generation (RAG) pipeline designed to extract, index, and query information from YouTube videos. This project allows users to bypass manual video consumption by performing semantic searches across video transcripts to get instant, context-aware answers.

Key Features
Automated Extraction: Seamlessly fetches transcripts using YouTubeTranscriptApi.

Semantic Chunking: Utilizes RecursiveCharacterTextSplitter to maintain logical flow and context within document fragments.

Efficient Embeddings: Leverages HuggingFace open-source models for generating high-dimensional vector representations.

Local Vector Storage: Uses FAISS (Facebook AI Similarity Search) for low-latency, localized vector retrieval without cloud overhead.

Context-Aware Logic: Implements LangChain and custom PromptTemplate to ensure precise, hallucination-free responses.

Tech Stack
Language: Python

Orchestration: LangChain

Vector DB: FAISS

Embeddings: HuggingFace Transformers

API: YouTube Transcript API

Installation
Bash
pip install langchain langchain-community langchain-text-splitters youtube-transcript-api faiss-cpu sentence-transformers
Project Structure
Transcript Loader: Connects to the YouTube API to pull text data.

Processing Layer: Splits text into semantic chunks for better retrieval accuracy.

Embedding Engine: Converts text into vectors.

RAG Chain: Integrates the vector store with an LLM to answer user queries based on the retrieved context.

How to Use
Clone the repository.

Input the YouTube Video URL or ID.

The system indexes the content into the FAISS vector store.

Ask a question regarding the video's content and receive a cited response.

Career Alignment
This project demonstrates proficiency in Natural Language Processing (NLP), Vector Databases, and LLM Orchestration, highlighting my ability to build end-to-end Machine Learning solutions that prioritize efficiency and scalability.
