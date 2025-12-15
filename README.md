# Task-Oriented Evaluation of LLM Pipelines for Knowledge-Intensive Document Tasks

## 1. Motivation

Large language models are usually evaluated on generic benchmarks, but real value in organizations depends on how well they support concrete document-centric tasks embedded in workflows.[web:11][web:14]  
This project studies how different LLM application patterns (prompting, retrieval-augmented generation, and simple prompt chaining) perform on knowledge-intensive tasks such as question answering, information extraction, and analytical summarization.[web:9][web:39]

## 2. Research Questions

- How do different LLM pipeline patterns perform on document-heavy tasks in terms of accuracy, robustness, and cost?[web:11]  
- When does retrieval improve factuality, and what trade-offs does it introduce (latency, complexity)?[web:6][web:12]  
- Which failure modes dominate in practice (retrieval, reasoning, or instruction following)?[web:11][web:35]

## 3. Tasks and Datasets

### 3.1 Task 1: Document Question Answering

- Objective: Answer questions over a collection of technical or knowledge documents.  
- Dataset: Subset of a public knowledge-intensive QA benchmark or synthetic QA pairs generated from technical documentation, inspired by recent work on automatic dataset generation.[web:24][web:25][web:39]  
- Input/Output: (documents, question) → answer in natural language.

### 3.2 Task 2: Information Extraction from Long Documents

- Objective: Extract structured fields (e.g., entities, dates, obligations, clause types) from contracts or reports.[web:32][web:34][web:37]  
- Dataset: Public or synthetic contract-like texts with labelled fields.  
- Input/Output: document → JSON with predefined keys.

### 3.3 Task 3: Multi-Document Analytical Summarization

- Objective: Produce a concise, decision-oriented summary from multiple related documents.[web:28][web:33]  
- Dataset: Small manually curated set of document clusters with reference summaries.  
- Input/Output: set of documents → short analytical summary.

## 4. Methods and Pipelines

The repository implements several reusable LLM pipelines:

- **Prompting**: direct zero-shot / few-shot prompts over full or chunked documents.  
- **RAG**: retrieval-augmented generation using embeddings and a vector database to ground answers in relevant passages.[web:9][web:12]  
- **Prompt chaining**: multi-step prompts (e.g., retrieve → outline → final answer) for more complex reasoning tasks.[web:30]

Technologies:

- Python, vector store (e.g., FAISS / Chroma), and open-source LLMs for local experiments.[web:9][web:38]  
- Configuration-driven experiments (YAML/JSON) to keep pipelines and tasks modular.[web:11]

## 5. Evaluation Protocol

For each task and pipeline, the project logs:

- Task success rate on a small labelled evaluation set.[web:27]  
- Faithfulness / hallucination rate based on human inspection of grounding in source documents.[web:14][web:30]  
- Latency and token usage per request.  
- Qualitative error categories (retrieval failure, reasoning error, instruction-following issue).[web:11][web:35]

Evaluation scripts are located in `evaluation/` and produce structured result files for further analysis.

## 6. Key Findings (to be filled after experiments)

This section summarizes the main observations across tasks:

- When retrieval-augmented generation significantly improves factuality and when it primarily adds complexity and latency.[web:6][web:12]  
- How robust different pipelines are to longer inputs and more complex instructions.  
- Which error modes dominate and how they relate to task and pipeline design.[web:11]

## 7. Implications for Applied Domains

Brief reflections on how these task patterns map to real-world workflows:

- **Legal / Compliance**: clause and obligation extraction, contract review, and risk summarization.[web:32][web:34][web:37]  
- **Engineering / Manufacturing**: technical documentation question answering and troubleshooting assistance.[web:23][web:31]  
- **Finance / Reporting**: analysis and summarization of reports and disclosures for decision support.[web:27][web:30]

The goal is to provide task-level insights that can inform the design of practical LLM applications in knowledge-intensive environments.[web:11][web:19]

## 8. Repository Structure

- `pipelines/`: LLM pipeline implementations (prompting, RAG, chaining).  
- `experiments/`: configuration files for running experiments on each task.  
- `data/`: pointers or scripts to download / generate datasets.  
- `evaluation/`: evaluation scripts and result aggregation.  
- `analysis.md`: deeper discussion of results and failure modes.  
- `limitations.md`: known limitations and ideas for future work.[web:11][web:14]

## 9. How to Run

- Environment setup instructions.  
- Commands or scripts to reproduce main experiments and regenerate the evaluation tables and plots.
