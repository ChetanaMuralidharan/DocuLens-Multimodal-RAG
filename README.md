# DocuLens - Multimodal RAG for Document Intelligence

DocuLens is a multimodal Retrieval-Augmented Generation (RAG) system that enables intelligent question answering over PDF documents by combining textual and visual information.

Unlike traditional RAG pipelines that rely solely on text retrieval, DocuLens treats figures and tables as first-class knowledge sources. The system extracts document content, indexes both textual and visual evidence, retrieves relevant information using a hybrid search strategy, and generates grounded answers with validated figure and table references.

---

## Key Features

### Multimodal Document Processing

* PDF text extraction using PyMuPDF
* Automatic figure and table detection
* Figure and table image extraction
* Context-preserving text chunking

### Hybrid Retrieval Pipeline

* BM25 sparse retrieval
* Dense retrieval using BGE embeddings
* FAISS vector indexing
* Figure and table caption retrieval

### Query Enhancement

* Query rewriting
* HyDE (Hypothetical Document Embeddings)

### Ranking and Relevance Optimization

* Reciprocal Rank Fusion (RRF)
* Cross-encoder reranking
* Hybrid semantic and lexical search

### Grounded Answer Generation

* Claude Sonnet-powered response generation
* Multimodal reasoning over text and visual evidence
* Concise and evidence-based answers
* Figure and table citation support

### Validation and Compliance

* Citation normalization
* Hallucination prevention
* Reference verification
* Submission-ready output generation

---

## System Architecture

PDF Document
→ Text Extraction
→ Figure & Table Extraction
→ Chunking & Embedding Generation
→ BM25 + FAISS Indexing
→ Query Rewriting + HyDE
→ Hybrid Retrieval
→ Reciprocal Rank Fusion
→ Cross-Encoder Reranking
→ Grounded LLM Response Generation
→ Citation Validation
→ Final Answer Output

---

## Technologies Used

* Python
* Anthropic Claude Sonnet
* PyMuPDF
* FAISS
* Sentence Transformers
* BM25
* NumPy
* Pandas
* Scikit-Learn
* Transformers

---

## Project Structure

```text
DocuLens/
│
├── README.md
├── requirements.txt
├── notebooks/
│   └── code_file.ipynb
│
├── reports/
│   └── Project_Report.pdf
│
├── outputs/
│   └── submission.csv
│
└── assets/
```

---

## Retrieval Strategy

DocuLens combines multiple retrieval techniques to improve answer quality:

1. BM25 sparse retrieval for exact keyword matching
2. Dense semantic retrieval using BGE embeddings
3. Query rewriting to improve search quality
4. HyDE-generated hypothetical answers for semantic retrieval
5. Reciprocal Rank Fusion (RRF) for combining retrieval results
6. Cross-encoder reranking for final relevance optimization

This hybrid approach improves retrieval robustness across both lexical and semantic queries.

---

## Results

The system successfully:

* Retrieves both textual and visual evidence
* Generates grounded answers from document content
* Correctly references figures and tables
* Prevents hallucinated citations through validation
* Produces structured submission outputs

---

## Future Enhancements

* Multi-document retrieval
* OCR-enhanced figure understanding
* Advanced multimodal embeddings
* Interactive document intelligence interface
* Support for enterprise-scale document collections

---

## Author

Chetana Muralidharan

Master's Student | Applied Data Intelligence

GitHub: https://github.com/ChetanaMuralidharan
