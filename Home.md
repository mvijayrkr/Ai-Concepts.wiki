Welcome to the Ai-Concepts wiki!

# 🎯 Production-Grade Hybrid Retrieval Engine for Hospitality Intelligence(FIP)

> **A State-of-the-Art (SOTA) Hybrid Retrieval-Augmented Generation (RAG) pipeline that combines High Recall and High Precision to surface the most relevant customer feedback for actionable business insights.**

---

## 📖 Overview

The **Feedback Intelligence Platform (FIP)** is an enterprise-grade Retrieval-Augmented Generation (RAG) engine built for **multi-location hospitality businesses**.

Traditional retrieval systems often fail to identify operational issues hidden inside customer feedback because they rely solely on keyword matching or semantic similarity.

This project implements a **production-ready two-stage retrieval architecture** that combines:

- 🔍 Sparse Retrieval (BM25)
- 🧠 Dense Semantic Retrieval (Embeddings)
- ⚖️ Distribution-Based Score Fusion (DBSF)
- 🎯 Cross-Encoder Reranking

to maximize both **Recall** and **Precision**.

The result is a retrieval engine capable of understanding **intent**, **context**, and **customer sentiment** rather than simply matching words.

---

# 🚀 Key Features

- ✅ Production-grade Hybrid RAG Architecture
- ✅ Intent-Enriched Query Expansion
- ✅ BM25 Sparse Retrieval
- ✅ Dense Semantic Retrieval using Sentence Transformers
- ✅ Distribution-Based Score Fusion (DBSF)
- ✅ Cross-Encoder Transformer Reranking
- ✅ High Recall + High Precision Retrieval
- ✅ Optimized for Hospitality & Customer Feedback Intelligence
- ✅ Easily extensible for any enterprise RAG application

---

# 🏗️ System Architecture

```text
                     Raw Manager Query
                             │
                             ▼
          ┌──────────────────────────────────┐
          │ Intent Query Expansion           │
          └──────────────┬───────────────────┘
                         │
          ┌──────────────┴──────────────┐
          │                             │
          ▼                             ▼
  Sparse Retrieval                Dense Retrieval
      (BM25)                     (Embeddings)
          │                             │
          └──────────────┬──────────────┘
                         ▼
          Distribution-Based Score Fusion
                  (Candidate Pool)
                         │
                         ▼
           Cross-Encoder Reranker
             (High Precision)
                         │
                         ▼
               Top-K Relevant Reviews
                         │
                         ▼
                 LLM / AI Assistant
                         │
                         ▼
            Actionable Business Insights
```

---

# ⚙️ Two-Stage Retrieval Strategy

## Stage 1 — High Recall / Low Compute

The objective of Stage 1 is to retrieve **all potentially relevant documents**.

It combines two complementary retrieval techniques:

### 🔹 Sparse Retrieval (BM25)

Performs traditional keyword matching.

Ideal for:

- Product IDs
- Menu Items
- Brand Names
- Exact Terms

---

### 🔹 Dense Retrieval (Semantic Search)

Uses Sentence Transformers to retrieve documents based on semantic similarity.

Ideal for understanding:

- Similar meaning
- Synonyms
- Context
- Natural language

Example

```
background music

≈

ambient music
```

---

### 🔹 Distribution-Based Score Fusion (DBSF)

Instead of choosing one retrieval strategy over another, FIP combines both scores.

```
Final Score

=

(Dense Score × Weight)

+

(BM25 Score × Weight)
```

This significantly improves Recall while maintaining retrieval diversity.

---

# Stage 2 — High Precision / High Compute

The top candidate documents are passed into a **Cross-Encoder Transformer**.

Current implementation:

```
BAAI/bge-reranker-large
```

Unlike Bi-Encoders, Cross-Encoders evaluate:

```
Query

+

Document
```

inside the same transformer.

Every query token interacts with every document token through **cross-attention**, allowing the model to understand:

- Intent
- Context
- Sentiment
- Negation
- Operational impact

---

# 🎯 Example Scenario

Restaurant Manager searches:

```
problems with background audio volume
```

Candidate Reviews:

### Review A

```
Great background acoustics.

The volume level was absolutely perfect.
```

---

### Review B

```
The ambient music was blasting so loudly
we could not hear each other.

Ruined the vibe.
```

---

## Traditional BM25

Ranks:

```
Review A ✅

Review B ❌
```

Reason:

Review B does not contain the exact keyword:

```
volume
```

---

## Dense Retrieval

Now understands:

```
background music

≈

ambient music
```

But still ranks Review A very highly because it is semantically similar.

---

## Cross-Encoder

The reranker evaluates:

```
Manager Query

+

Review Text
```

It correctly understands:

```
complaints

↓

blasting

↓

ruined the vibe
```

Review B becomes Rank #1.

---

# 📈 Why This Matters

Traditional retrieval systems fail because they suffer from:

## 1. Vocabulary Mismatch

Different words.

Same meaning.

Example

```
volume

vs

blasting music
```

---

## 2. Intent Blindness

A compliment and a complaint may have similar embeddings.

The retriever doesn't understand what the user actually wants.

---

## 3. Positional Bias

Hybrid search using RRF combines rankings mathematically.

It cannot determine whether a document is:

- Positive
- Negative
- Actionable

---

## Cross-Encoder Fix

The reranker computes **token-level cross attention**, allowing it to detect:

```
Complaint

>

Compliment
```

for operational queries.

---

# 📦 Installation

Create a Python environment.

```bash
python -m venv .venv

source .venv/bin/activate
```

Install dependencies.

```bash
pip install rank-bm25 sentence-transformers numpy
```

---

# 🤖 Models Used

## Embedding Model

```
all-MiniLM-L6-v2
```

Used for:

- Semantic Retrieval
- Dense Search

---

## Cross Encoder

```
BAAI/bge-reranker-large
```

Used for:

- Precision Reranking

---

The first execution automatically downloads model weights from Hugging Face.

---

# ⚙️ Configuration

The retrieval engine exposes configurable parameters.

## Dense Weight

```python
dense_weight=0.65
```

Controls the balance between:

- Sparse Retrieval
- Dense Retrieval

Higher values:

- More semantic search

Lower values:

- More keyword search

Recommended:

```
0.65
```

---

# 📊 Retrieval Pipeline

```text
User Query
      │
      ▼
Intent Query Expansion
      │
      ▼
Sparse Retrieval (BM25)
      │
      ▼
Dense Retrieval
      │
      ▼
Distribution-Based Score Fusion
      │
      ▼
Top Candidate Documents
      │
      ▼
Cross-Encoder Reranker
      │
      ▼
Top-K Context
      │
      ▼
LLM
      │
      ▼
Business Insight
```

---

# 🎯 Use Cases

The architecture is applicable beyond hospitality.

Examples include:

- 🍽️ Restaurant Review Intelligence
- 🏨 Hotel Feedback Analysis
- 🛒 E-commerce Product Reviews
- 📞 Customer Support Analytics
- 🩺 Healthcare Feedback
- 💳 Financial Customer Complaints
- 📚 Enterprise Knowledge Search
- 🤖 AI Assistants
- 📄 Document Intelligence

---

# 📌 Key Takeaways

- High Recall identifies all potentially relevant documents.
- High Precision ensures only the most relevant context reaches the LLM.
- Hybrid Retrieval combines keyword and semantic search.
- Cross-Encoder reranking significantly improves retrieval quality.
- Better retrieval leads to better context.
- Better context leads to better LLM responses.
- Better LLM responses drive better business decisions.

---

# 🚀 Future Enhancements

- Query Intent Classification
- Multi-Vector Retrieval
- ColBERT Retrieval
- Metadata Filtering
- Parent-Child Retrieval
- Multi-Hop RAG
- Graph RAG
- Agentic Retrieval Workflows
- Adaptive Query Rewriting
- LLM-as-a-Judge Evaluation
- Retrieval Observability Dashboard

---

# 📄 License

This project is intended for educational, research, and enterprise experimentation purposes.

---

## ⭐ If you found this project useful, consider giving it a Star!
