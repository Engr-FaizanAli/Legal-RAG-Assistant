# Legal RAG Assistant

A domain-specific Retrieval-Augmented Generation (RAG) assistant built for Pakistani company law. It enables users to ask natural-language legal questions and receive grounded answers from statutory material through a simple web interface.

## Problem

Legal and regulatory documents are long, structured, and difficult to search efficiently with keyword lookup alone. Users often know the issue they want to understand, but not the exact section number or formal wording used in the law.

This creates practical problems:

- slow manual legal lookup
- poor navigation across long statutory documents
- difficulty answering plain-language questions from legal text
- missed relevance when search depends only on keywords

## Solution

This assistant is designed to make statutory material easier to search and use in real workflows.

It supports:

- plain-language legal questions
- section-specific citation queries
- grounded answers from retrieved statutory context
- a clean web interface for demonstration and usage

## Key Capabilities

- Natural-language legal search
- Citation-aware retrieval
- Section-focused answer generation
- Domain-specific retrieval over company law documents
- Web-based interface for legal knowledge access

## Example Questions

- What are the powers of board of a company?
- What does section 183 say about powers of board?
- How is an independent director selected?
- What is required for registration of memorandum and articles?

## Business Value

- reduces time spent navigating legal material
- improves access to legal knowledge for non-expert users
- supports compliance and internal legal workflows
- demonstrates a reusable RAG pattern for document-heavy domains

## Potential Applications

The same architecture can be adapted for:

- contracts
- compliance manuals
- SOPs
- HR policies
- internal knowledge bases
- financial regulations
- healthcare documentation

## Screenshots

### Home Screen

![Home Screen](assets/screenshots/01-home-screen.png)

### Plain-Language Legal Query

![Board Powers Query](assets/screenshots/02-board-powers-query.png)

### Citation-Style Query

![Section 183 Query](assets/screenshots/03-section-183-query.png)

### Corporate Governance Query

![Independent Director Query](assets/screenshots/04-independent-director-query.png)

### Registration Requirements Query

![Memorandum Registration Query](assets/screenshots/05-memorandum-registration-query.png)

## Tech Stack

- Python
- Streamlit
- Pinecone
- SentenceTransformers
- Hugging Face Transformers
- Retrieval-Augmented Generation

## Public Showcase Notes

This repository is intended as a portfolio showcase only. It presents the business problem, user-facing workflow, and sample outputs without exposing implementation details or source code.
