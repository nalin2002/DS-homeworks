# HW: Building a Retrieval Pipeline for a RAG System

## Objective

In this assignment, you will build the **data pipeline and retrieval infrastructure** for a research-paper question answering system using a public arXiv dataset.

The goal is **not** to train or implement an LLM. Instead, your focus will be on the **data engineering pipeline** that enables retrieval.

You will:

- ingest and clean a large JSON dataset of research papers  
- transform it into an efficient analytical format  
- split documents into chunks suitable for retrieval  
- generate and store embeddings using a provided function  
- build a FAISS vector index  
- implement top-k retrieval for user queries  

## Learning Goals

By the end of this assignment, you should be able to:

- work with a large semi-structured JSON dataset  
- design an ETL pipeline for text data  
- implement document chunking for retrieval  
- construct a FAISS index for similarity search  
- retrieve relevant documents for queries  
- understand tradeoffs in modern AI data systems  

## Dataset

Use the **arXiv dataset (JSON format)** provided in the repo. 

Each record contains:

```json
{
   "id":"0704.0002",
   "submitter":"Louis Theran",
   "authors":"Ileana Streinu and Louis Theran",
   "title":"Sparsity-certifying Graph Decompositions",
   "comments":"To appear in Graphs and Combinatorics",
   "journal-ref":null,
   "doi":null,
   "report-no":null,
   "categories":"math.CO cs.CG",
   "license":"http://arxiv.org/licenses/nonexclusive-distrib/1.0/",
   "abstract":"  We describe a .",
   "versions":[
      {
         "version":"v1"
      }
   ],
   "update_date":"2008-12-13"
}

```
## Pipeline:

![Alt Text](/Users/nalinprabhath/Downloads/hw4_pipeline.png)

## Stages Description:

### 1. Data Ingestion

You will begin by loading the raw arXiv JSON dataset.

The dataset is provided in JSON format, where each row represents a paper. Your task is to read this data and convert it into a structured format (e.g., a DataFrame or equivalent).

You should ensure that your ingestion logic:
- handles large files efficiently
- gracefully skips malformed rows (if any)
- produces a dataset that can be further processed

---

### 2. Data Cleaning and Schema Selection

At this stage, you will clean the dataset and define the schema that will be used throughout the pipeline.

Your pipeline should:
- remove unusable or invalid records (e.g., missing or empty abstracts)
- remove duplicate papers
- normalize and standardize fields where appropriate
- extract relevant metadata from the dataset

At minimum, your cleaned dataset should retain:
- `id`
- `title`
- `abstract`
- `categories`
- `update_date`

You may include additional fields if you find them useful.

You should produce a clean, well-defined schema that is consistent and suitable for downstream processing.

📌 *In your README, briefly justify your schema choices based on the retrieval task and also the noisy data .*

---

### 3. Parquet Storage

Store the cleaned dataset in **Parquet format**.

Parquet is a columnar storage format commonly used in data engineering pipelines due to its efficiency in storage and query performance.

Your output at this stage should be a structured dataset stored in Parquet format that can be reused in later steps.

---

### 4. Document Chunking

Retrieval systems operate on smaller units of text rather than full documents.

In this step, you will split each abstract into smaller chunks.

Your chunking strategy should:
- produce chunks of approximately **150–250 words**
- optionally include overlap between chunks
- preserve metadata such as `paper_id`, `category`, and `year` (derived from `update_date`)

You are free to design your own chunking logic, but it should be consistent and suitable for retrieval.

📌 *In your README, briefly explain your chunking strategy.*

---

### 5. Embedding Generation

Each chunk must be converted into a vector representation (embedding).

You are **not required to implement the embedding model**.

We provide a function in the repository:

```python
get_embedding(text: str) -> list[float]
```
Your task is to:
- use this function to generate embeddings for each chunk
- design a pipeline that processes chunks efficiently (batching is recommended)
- ensure that each chunk is correctly mapped to its embedding
You should use this function to generate embeddings for each chunk and build an embedding dataset.

---

### 6. Embedding Storage

Store the embeddings along with their corresponding chunk metadata in a structured format (e.g., Parquet).

This dataset should include:
- chunk identifiers
- original metadata
- embedding vectors

This stored representation will be used to build the retrieval index.

---

### 7. FAISS Index Construction

Using the embedding dataset, build a vector similarity index using FAISS.

Your implementation should:
- load embeddings from storage
- construct a FAISS index
- maintain a mapping between index entries and chunk metadata

You should ensure that the index and metadata can be reused later for retrieval.

---

### 8. Query Embedding

At query time, user queries must be converted into embeddings.

You should reuse the same provided function:
```python
get_embedding(text: str) -> list[float]
```

---

### 9. Top-k Retrieval

Using the FAISS index, retrieve the **top-k most relevant chunks** for a given query.

You will implement the retrieval logic that:
- takes a query as input
- computes its embedding
- performs similarity search using the FAISS index
- returns the most relevant chunks along with their metadata

Your retrieval results should be meaningful and relevant to the input query.

---

### 10. Answer Generation

Once relevant chunks are retrieved, they are passed to an answer generation function.

You are **not required to implement this step**.

We provide a function in the repository:

```python
generate_answer(question: str, retrieved_chunks: list[str]) -> str
```
Your responsibility is to:
- correctly pass the retrieved chunks into this function
- ensure the pipeline runs end-to-end

---

## Submission Requirements

You must submit:

1. A Jupyter Notebook (`.ipynb`) containing your full pipeline.

2. Retrieval results for the provided queries (top-k retrieved chunks).

3. Sample outputs from each stage of your pipeline, including:
   - cleaned dataset (first few rows)
   - chunked dataset (first few rows)
   - embedding dataset (first few rows)

You are NOT required to submit full datasets such as:
- full embedding files
- FAISS index files

However, your notebook should demonstrate that these components were successfully built and used.

