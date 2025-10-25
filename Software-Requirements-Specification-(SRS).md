# Software Requirements Specification (SRS)

**Project Title:** Retrieval-Augmented Generation (RAG) Pipelining System for University Legal Documents <br>
**Author:** Sezer Çot <br>
**Department:** Computer Engineering, Boğaziçi University <br>
**Date:** October 2025 <br>
**Version:** 1.0 <br>

---

## 1. Introduction

### 1.1 Purpose

This document specifies the requirements for the development of a **Retrieval-Augmented Generation (RAG) Pipelining System** that processes and answers natural-language queries regarding the **legal and regulatory documents** of Boğaziçi University’s departments.

The system aims to provide a reliable, explainable, and language-aware question-answering interface to help students, advisors, and administrators quickly find information within complex academic regulations.

---

### 1.2 Scope

The RAG Pipelining System will:

* Ingest and process university legal and academic documents (PDFs, regulations, course prerequisites, graduation rules, etc.).
* Embed and index document chunks for semantic search.
* Retrieve relevant document sections in response to user questions.
* Generate context-aware, citation-based answers using Large Language Models (LLMs).
* Provide a web or API interface for interactive querying.

**Expected Outcomes:**

* Increased accessibility of departmental rules and regulations.
* Higher accuracy and transparency in answering academic queries.
* A scalable, research-grade RAG framework applicable to multilingual domains.

---

### 1.3 Definitions, Acronyms, and Abbreviations

| Term                   | Definition                                                   |
| ---------------------- | ------------------------------------------------------------ |
| **RAG**                | Retrieval-Augmented Generation                               |
| **LLM**                | Large Language Model                                         |
| **Chunk**              | A semantically coherent text segment derived from a document |
| **Embedding**          | A numerical vector representation of text                    |
| **Pinecone / LanceDB** | Vector databases used for semantic search                    |
| **FastAPI**            | Python web framework for REST API development                |

---

### 1.4 References

1. Lewis, P. et al., “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks,” *NeurIPS 2020.*
2. OpenAI API Documentation – [https://platform.openai.com/docs](https://platform.openai.com/docs)
3. Pinecone Documentation – [https://docs.pinecone.io/](https://docs.pinecone.io)
4. IEEE Std 830-1998 – *IEEE Recommended Practice for Software Requirements Specifications*

---

### 1.5 Overview

This document details the functional and non-functional requirements, system architecture, interfaces, constraints, and quality goals for the RAG Pipelining System. It serves as a foundation for implementation, testing, and evaluation.

---

## 2. Overall Description

### 2.1 Product Perspective

The system follows a **modular pipeline architecture**:

```mermaid
graph LR
A[PDF Loader] --> B[Text Preprocessor]
B --> C[Chunker]
C --> D[Embedder]
D --> E[Vector Database]
F[User Query] --> G[Query Preprocessor]
G --> H[Retriever]
H --> I[Re-Ranker]
I --> J[LLM Generator]
J --> K[Answer + Citation Renderer]
E --> H
```

This architecture allows flexible substitution of components (e.g., changing embedding models or databases) without affecting the entire pipeline.

---

### 2.2 Product Functions

1. **Document Ingestion** – Parse and extract text from official university PDF documents.
2. **Text Preprocessing** – Clean text, remove headers/footers, normalize Unicode, and segment by legal articles.
3. **Chunking** – Split documents into semantically meaningful units with metadata.
4. **Embedding Generation** – Convert chunks into vector embeddings.
5. **Indexing** – Store embeddings and metadata in a vector database.
6. **Query Interface** – Accept natural language questions from users.
7. **Retrieval** – Perform similarity search for relevant chunks.
8. **Re-Ranking (optional)** – Improve ranking accuracy with a cross-encoder model.
9. **Answer Generation** – Generate human-readable, citation-supported answers.
10. **Result Presentation** – Display retrieved sources alongside generated answers.

---

### 2.3 User Characteristics

| User Type             | Description                               | Technical Level |
| --------------------- | ----------------------------------------- | --------------- |
| **Student**           | Queries course or graduation regulations. | Basic           |
| **Advisor / Faculty** | Searches academic policy for guidance.    | Intermediate    |
| **Administrator**     | Adds or updates legal documents.          | Intermediate    |
| **Researcher**        | Evaluates RAG model performance.          | Advanced        |

---

### 2.4 Constraints

* Documents primarily in **Turkish**, requiring multilingual embeddings.
* Limited compute for LLM inference (use of APIs preferred).
* Sensitive data protection (university regulations may contain internal notes).
* Must run within typical university server or local deployment environment.

---

### 2.5 Assumptions and Dependencies

* The documents are publicly accessible and properly formatted (PDF or text).
* External APIs (OpenAI, Pinecone) remain available and stable.
* Internet connectivity is available for embedding or generation calls.
* Users will query in Turkish or English.

---

## 3. Specific Requirements

### 3.1 Functional Requirements

#### 3.1.1 Document Ingestion

* **FR1.1:** The system shall extract text from PDFs and DOCX files.
* **FR1.2:** The system shall remove tables of contents and repeated headers.
* **FR1.3:** The system shall store metadata (title, article number, file path).

#### 3.1.2 Chunking & Embedding

* **FR2.1:** The system shall chunk documents into segments of 300–1000 tokens.
* **FR2.2:** Each chunk shall be associated with metadata.
* **FR2.3:** The system shall compute embeddings using a multilingual model.

#### 3.1.3 Indexing

* **FR3.1:** The system shall store embeddings in a vector database.
* **FR3.2:** The system shall support CRUD operations on documents.

#### 3.1.4 Query & Retrieval

* **FR4.1:** The system shall accept natural-language queries.
* **FR4.2:** The system shall retrieve top-k relevant chunks.
* **FR4.3:** The system shall re-rank retrieved chunks if re-ranking is enabled.

#### 3.1.5 Answer Generation

* **FR5.1:** The system shall combine retrieved chunks with the user query.
* **FR5.2:** The system shall generate a concise answer using an LLM.
* **FR5.3:** The system shall include citations from the retrieved documents.

#### 3.1.6 Interface

* **FR6.1:** The system shall provide both a web UI and REST API.
* **FR6.2:** The API shall support endpoints: `/upload`, `/query`, `/evaluate`.

---

### 3.2 Non-Functional Requirements

| Category            | Description                                               |
| ------------------- | --------------------------------------------------------- |
| **Performance**     | Query response time < 3 s for 10 000 chunks.              |
| **Scalability**     | Support addition of new documents without reindexing all. |
| **Security**        | No data leakage; restrict uploads to authorized users.    |
| **Reliability**     | 99% uptime under normal load.                             |
| **Maintainability** | Modular and documented code structure.                    |
| **Usability**       | Simple UI, bilingual query support.                       |
| **Explainability**  | Each answer must include source citations.                |
| **Compatibility**   | Runs on Linux and macOS environments.                     |

---

### 3.3 System Interfaces

| Interface              | Description                                                                |
| ---------------------- | -------------------------------------------------------------------------- |
| **User Interface**     | Web-based dashboard (Streamlit or React).                                  |
| **API Interface**      | RESTful endpoints for programmatic queries.                                |
| **Database Interface** | Connection to Pinecone or LanceDB for embeddings; PostgreSQL for metadata. |

---

### 3.4 Data Requirements

* **Input:** University legal PDFs (e.g., undergraduate regulation, course catalog).
* **Output:** JSON objects containing chunked text, embeddings, and metadata.
* **Storage:** Each document indexed with unique `doc_id` and `chunk_id`.

---

### 3.5 System Model (Example Data Flow)

```mermaid
graph LR
A[User Query] --> B[Preprocessing]
B --> C[Retriever]
C --> D[Re-Ranker]
D --> E[LLM Generator]
E --> F[Answer + Citations]
G[Legal Docs] --> H[Chunker]
H --> I[Embedder]
I --> J[Vector DB]
J --> C
```

---

## 4. Quality Attributes

| Attribute        | Metric                           |
| ---------------- | -------------------------------- |
| **Accuracy**     | ≥ 0.85 precision@5               |
| **Fluency**      | 4/5 average in human evaluation  |
| **Latency**      | ≤ 3 s average response           |
| **Transparency** | 100% answers have cited chunks   |
| **Localization** | Full Turkish and English support |

---

## 5. Appendices

### 5.1 Use Case Example

**Use Case:** A student asks:

> “CMPE451 dersini almadan mezun olabilir miyim?”

**System Flow:**

1. Query preprocessed → embedding generated.
2. Relevant chunks from “Undergraduate Regulation” retrieved.
3. LLM generates answer:

   > “Hayır. CMPE451 dersi, mezuniyet ön koşullarından biridir (Madde 28, Bölüm 4).”
4. Citation displayed with rule reference.

---

