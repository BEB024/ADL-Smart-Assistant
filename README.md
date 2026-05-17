# Smart Q&A Assistant with Hybrid Search

## Project Overview

This project is a Smart Question-Answering Assistant that retrieves and generates answers to technical Artificial Intelligence and Data Science questions using hybrid search.

The system indexes a StackExchange-style technical corpus, retrieves relevant passages using both keyword-based and semantic search, combines retrieval results using hybrid fusion, and generates clear answers with cited sources. An interactive Gradio interface is included for live testing and demonstration.

The project was developed for the Advanced Deep Learning / Generative AI final project.

---

## Main Features

- BM25 keyword-based lexical retrieval
- Semantic retrieval using MiniLM sentence embeddings
- Hybrid retrieval using:
  - Reciprocal Rank Fusion
  - Score-based fusion
- Retrieval-Augmented Generation answer pipeline
- Source citations such as `[S1]`, `[S2]`, and `[S3]`
- Retrieved source table for transparency
- Optional OpenAI-based answer generation
- Local HuggingFace instruction model generation
- Interactive Gradio web interface
- Built-in retrieval evaluation using MAP@10, MRR@10, and nDCG@10

---

## Project Goal

The goal of the project is to build a technical Q&A assistant that can:

1. Index a provided document set.
2. Retrieve relevant passages.
3. Generate clear and factual answers.
4. Cite the retrieved sources used in each answer.
5. Provide an easy-to-use interface for live testing and demo.

---

## Dataset

The project uses two StackExchange-style JSON datasets:

| Dataset File | Domain | Records |
|---|---:|---:|
| `top_ai_questions.json` | Artificial Intelligence | 750 |
| `top_datascience_questions.json` | Data Science | 750 |
| **Total** | **AI + Data Science** | **1,500** |

Each record contains fields such as:

- Question title
- Question body
- Tags
- Source link
- Score
- View count
- Answer count
- Question ID

After preprocessing, all 1,500 records are converted into clean documents and split into 2,026 searchable passages.

---

## System Architecture

The system follows this pipeline:

```text
User Question
     |
     v
Query Processing
     |
     v
BM25 Retrieval + Semantic Retrieval
     |
     v
Hybrid Fusion
     |
     v
Top Retrieved Sources
     |
     v
RAG Context Construction
     |
     v
Answer Generation
     |
     v
Cited Final Answer + Source Table