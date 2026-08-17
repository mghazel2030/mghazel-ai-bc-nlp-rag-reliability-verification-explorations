#  NLP — RAG Pipeline: Generation, Anchor Prompting, Defensive Grounding, and Citations

**Mohsen Ghazel | August 2026**

This repository contains is a complete, well-documented Jupyter Notebook tutorial which focuses on the complete end-to-end Retrieval-Augmented Generation (RAG) pipeline using **OpenAI Responses API**, **ChromaDB**, semantic search, threshold filtering, grounded prompt engineering, and transparent source attribution.

------------------------------------------------------------------------

# Table of Contents

1.  Project Overview
2.  Learning Objectives
3.  Topics Covered
4.  Repository Structure
5.  Prerequisites
6.  Installation
7.  Required Python Packages
8.  Notebook Workflow
9.  RAG Pipeline Architecture
10. Major Notebook Sections
11. Running the Notebook
12. Expected Learning Outcomes
13. Best Practices
14. Common Pitfalls
15. References
16. Future Improvements
17. License

------------------------------------------------------------------------

# 1. Project Overview

This notebook completes the Retrieval-Augmented Generation (RAG)
pipeline.

Students learn how to:

-   Connect to a persistent ChromaDB knowledge base
-   Retrieve semantically relevant document chunks
-   Filter weak matches using distance thresholding
-   Construct an augmented context
-   Build professional Anchor Prompts
-   Generate grounded responses using the OpenAI Responses API
-   Produce transparent citations
-   Evaluate hallucination behaviour
-   Compare RAG-enabled and non-RAG generation

------------------------------------------------------------------------

# 2. Learning Objectives

After completing this notebook you should understand:

-   Retrieval vs Generation
-   Augmented prompting
-   Semantic search
-   Embedding-based retrieval
-   Threshold logic
-   Context construction
-   Anchor Prompting
-   Defensive Grounding
-   Hallucination mitigation
-   Citation generation
-   Programmatic source attribution

------------------------------------------------------------------------

# 3. Topics Covered

-   OpenAI Responses API
-   text-embedding-3-small
-   ChromaDB
-   Persistent vector databases
-   Semantic Search
-   Distance Scores
-   Threshold Filtering
-   Prompt Engineering
-   Retrieval-Augmented Generation
-   Context Stuffing
-   Hallucination Testing
-   Citation Stress Testing

------------------------------------------------------------------------

# 4. Repository Structure

``` text
<repository>/
│
├── nlp_rag_reliability_robustness.ipynb
├── assets
├── README.md
├── requirements.txt

```

------------------------------------------------------------------------

# 5. Prerequisites

Students should already understand:

-   Python
-   Functions
-   Classes
-   NumPy
-   Pandas
-   OpenAI API
-   Embeddings
-   ChromaDB
-   Semantic Search
-   Threshold Logic

------------------------------------------------------------------------

# 6. Installation

``` bash
git clone <repository>

cd <repository>

python -m venv .venv

source .venv/bin/activate
# Windows
# .venv\Scripts\activate

pip install -r requirements.txt
```

Configure:

``` text
OPENAI_API_KEY=your_api_key
```

------------------------------------------------------------------------

# 7. Required Packages

-   openai
-   chromadb
-   pandas
-   numpy
-   matplotlib
-   jupyter
-   ipykernel

------------------------------------------------------------------------

# 8. Notebook Workflow

``` text
Question
    ↓
Embedding
    ↓
ChromaDB Retrieval
    ↓
Top-K Ranking
    ↓
Threshold Filtering
    ↓
Accepted Chunks
    ↓
Labeled Context
    ↓
Anchor Prompt
    ↓
GPT Generation
    ↓
Grounded Answer
    ↓
Source Citations
```

------------------------------------------------------------------------

# 9. Major Notebook Sections

1.  Environment Setup
2.  API Key
3.  ChromaDB Connection
4.  Sample Knowledge Base
5.  Embedding Function
6.  Retrieval Helper
7.  Threshold Filtering
8.  Context Builder
9.  Anchor Prompt Builder
10. Grounded Generation
11. Source Attribution
12. RAG vs Non-RAG
13. Context Stuffing
14. Hallucination Tests
15. Citation Stress Tests
16. Complete RAG Function
17. Reflection

------------------------------------------------------------------------

# 10. Running the Notebook

Run all notebook cells sequentially.

Expected workflow:

1.  Load API key
2.  Connect ChromaDB
3.  Retrieve documents
4.  Filter retrievals
5.  Build context
6.  Generate grounded answer
7.  Inspect citations
8.  Compare RAG and non-RAG
9.  Perform experiments

------------------------------------------------------------------------

# 11. Expected Learning Outcomes

By the end of the notebook students should be able to:

-   Design complete RAG systems
-   Debug retrieval quality
-   Tune retrieval thresholds
-   Engineer grounded prompts
-   Reduce hallucinations
-   Interpret retrieval distances
-   Evaluate context quality
-   Build trustworthy AI assistants

------------------------------------------------------------------------

# 12. Best Practices

-   Separate system prompts from user questions.
-   Keep retrieved context concise.
-   Reject weak retrievals.
-   Never fabricate citations.
-   Display retrieved evidence programmatically.
-   Tune thresholds experimentally.
-   Validate citations against retrieved metadata.

------------------------------------------------------------------------

# 13. Common Pitfalls

-   Using excessive Top-K values
-   Mixing instructions with user prompts
-   Ignoring threshold filtering
-   Hallucinating unsupported facts
-   Trusting generated citations without verification
-   Forgetting to inspect retrieval distances

------------------------------------------------------------------------

# 14. References

## Course Material

-   **Lesson 18 - Overview** — course overview supplied with the project

## Documentation

-   OpenAI Python SDK
-   OpenAI Responses API
-   OpenAI Embeddings API
-   ChromaDB Documentation
-   Python Documentation
-   Pandas Documentation
-   NumPy Documentation
-   Matplotlib Documentation
-   Jupyter Notebook Documentation

------------------------------------------------------------------------

# 15. Future Improvements

Possible extensions include:

-   Hybrid Search (Keyword + Semantic)
-   Cross-Encoder Re-ranking
-   Metadata Filtering
-   Query Expansion
-   Multi-Vector Retrieval
-   Multi-Agent RAG
-   Graph RAG
-   Streaming Responses
-   Automatic Citation Verification
-   Evaluation Metrics (Faithfulness, Groundedness, Precision, Recall)
-   RAGAS integration
-   LangGraph workflows
-   Production deployment using FastAPI
-   Monitoring and observability
-   Vector database benchmarking

------------------------------------------------------------------------

# 16. License

Educational use.
