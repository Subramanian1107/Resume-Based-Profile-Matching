# Resume Matching using RAG

## Overview

This project implements a Retrieval Augmented Generation (RAG) based Resume Matching System.

The system:

1. Loads resumes from PDF/DOCX/TXT files
2. Chunks resumes into semantic sections
3. Creates embeddings using Sentence Transformers
4. Stores embeddings in ChromaDB
5. Performs semantic retrieval
6. Combines BM25 keyword search with vector search
7. Ranks candidates
8. Provides explanations for matches

---

## Architecture

Resume
→ Section Chunking
→ Embeddings
→ ChromaDB

Job Description
→ Embedding

Hybrid Retrieval
→ Semantic Search
→ BM25 Search

Ranking
→ Metadata Filtering
→ Top Candidates

---

## Setup

pip install -r requirements.txt

---

## Build Vector Database

python src/resume_rag.py

---

## Match Candidates

python src/job_matcher.py

---

## Evaluate

python src/evaluation.py

---

## Metrics

Top-1 Accuracy

Top-3 Accuracy

Top-5 Accuracy

Recall@K

Mean Reciprocal Rank (MRR)

Latency

---

## Dataset

30 Resumes

5 Job Descriptions

---

## Future Improvements

OpenAI Embeddings

Cross Encoder Re-ranking

Pinecone

LLM-Based Skill Extraction

GraphRAG
