# FrameworkLens

**Portfolio project:** A production-style RAG system for analyzing AI agent frameworks, orchestration patterns, memory models, and tool-use workflows across official documentation and technical guides.

## Why this project

This project is designed to be:
- portfolio-relevant
- useful for understanding a hot AI domain
- realistic to build in phases
- strong on retrieval, citation, and cross-source comparison

Instead of scraping the whole internet, the assistant focuses on a curated corpus of agent-framework documentation and high-signal technical pages.

## Core user questions

The MVP should answer questions like:
- How do LangGraph, AutoGen, and CrewAI differ in workflow orchestration?
- Which frameworks explicitly support memory, tools, and human-in-the-loop review?
- What patterns show up across agent systems for planning and state management?
- Which sources discuss multi-agent coordination versus single-agent workflows?
- How do vendor docs describe guardrails, approval steps, and failure handling?


## Architecture roadmap

The project should evolve in three deliberate phases so it grows from a credible MVP into a production-style RAG system.

### Phase 1: Foundations
- ingest curated web documents from approved sources
- clean and normalize page content
- chunk documents into retrieval-friendly sections
- store embeddings in a local vector database
- retrieve top-k relevant chunks for each query
- generate grounded answers with citations to source pages and sections

### Phase 2: Production readiness
- add hybrid retrieval with keyword search plus dense vector retrieval
- merge and rank hybrid candidates before answer generation
- add a reranking layer using a cross-encoder or hosted reranker
- enforce citation-backed answering with abstain behavior when support is weak
- version prompts and retrieval settings in config files
- add configurable retrieval policies for search, comparison, and summarization flows

### Phase 3: Evaluation and CI/CD
- create a golden dataset of manually verified questions and expected evidence
- add offline evaluation for faithfulness, relevance, and citation quality
- integrate regression checks into CI so quality drops fail the build
- track retrieval and answer quality across architecture changes

## Recommended source set

Start with 6 sources and a target corpus of about 50 to 60 pages total.

### Primary sources
1. LangGraph docs and concept pages
2. Microsoft AutoGen docs
3. CrewAI docs
4. LlamaIndex workflow and agent docs
5. OpenAI guides related to agents, tools, and orchestration
6. Anthropic guides related to tool use, workflows, and agents

### Target page count
- LangGraph: 10 to 12 pages
- AutoGen: 8 to 10 pages
- CrewAI: 8 to 10 pages
- LlamaIndex: 8 to 10 pages
- OpenAI: 6 to 8 pages
- Anthropic: 6 to 8 pages

Total target: 50 to 60 pages

## Page selection rules

Include:
- architecture overviews
- concepts pages
- workflow guides
- tool use guides
- memory/state pages
- multi-agent or orchestration docs
- a small number of high-signal technical blog posts if clearly relevant

Avoid:
- changelogs
- release notes spam
- thin landing pages
- duplicate navigation mirrors
- marketing fluff with no technical substance

## Metadata schema

Each page record should store:
- id
- url
- title
- source
- page_type
- topic_tags
- headings
- scraped_at
- raw_html_path
- cleaned_text_path
- word_count
- language

Each chunk should store:
- chunk_id
- document_id
- source
- title
- url
- section_path
- page_type
- topic_tags
- text
- token_estimate
- embedding_model
- embedded_at

## Suggested topic tags

Use normalized tags where possible:
- agents
- orchestration
- workflow
- state
- memory
- tools
- tool-calling
- human-in-the-loop
- multi-agent
- planning
- evaluation
- guardrails
- tracing

## MVP features

The MVP should cover the Phase 1 foundation cleanly, while leaving clear extension points for hybrid retrieval, reranking, and evaluation gating.


### 1. Curated ingestion
- ingest selected URLs from approved source list
- fetch page HTML
- extract main content
- keep metadata and cleaned text

### 2. Chunking pipeline
- chunk by heading and section where possible
- avoid tiny or navigation-heavy chunks
- preserve source and section metadata

### 3. Embedding and indexing
- generate embeddings for chunks
- store vectors in a local vector database
- support metadata filtering by source and tag

### 4. Retrieval
- semantic search over all indexed chunks
- top-k retrieval with source-aware ranking
- optional metadata filters like source and topic
- design retrieval interfaces so BM25 plus vector hybrid retrieval can be added without restructuring the app

### 5. Grounded Q&A
- answer based only on retrieved chunks
- return citations with title, source, and URL
- avoid unsupported synthesis when evidence is weak
- implement an explicit abstain path when retrieved evidence does not support a confident answer

### 6. Cross-framework comparison
- compare multiple frameworks across dimensions like:
  - orchestration
  - memory
  - tool use
  - human review
  - state management

## Recommended stack

### Frontend
- Next.js
- simple chat + search UI
- citations panel with source links

### Backend
- Python FastAPI or Node.js backend
- Python has an edge if PDF or more advanced parsing, reranking, or evaluation tooling gets added later

### Ingestion and parsing
- Playwright or lightweight fetch pipeline for page capture
- Readability-style extraction or Trafilatura for content cleaning
- optional BeautifulSoup-based cleanup if using Python

### Embeddings
Choose one to start:
- OpenAI embeddings for fastest path
- local embeddings later if cost/privacy matters

### Hybrid retrieval
Plan for a retrieval layer with:
- dense vector search
- BM25 or equivalent keyword retrieval
- merged candidate set before reranking

### Reranking
Add a reranking stage in Phase 2 using one of:
- Cohere rerank
- sentence-transformers cross-encoder
- another cross-encoder reranker with good latency for local evaluation

### Vector store
Choose one:
- Qdrant
- Chroma
- pgvector

For MVP, Qdrant or Chroma is fine.

## Suggested project structure

```text
projects/agentic-workflow-intelligence-assistant/
├── README.md
├── project-memory.md
├── docs/
│   ├── scope.md
│   ├── architecture.md
│   ├── mvp-spec.md
│   ├── source-plan.md
│   ├── evaluation-plan.md
│   └── decisions/
├── configs/
│   ├── retrieval/
│   └── prompts/
├── data/
│   ├── raw/
│   ├── processed/
│   └── eval/
├── src/
│   ├── ingestion/
│   ├── retrieval/
│   ├── generation/
│   └── evaluation/
├── tests/
│   └── regression/
├── outputs/
│   └── reports/
└── backlog/
    └── next-steps.md
```

## MVP milestones

### Milestone 1: Corpus setup
- finalize source list
- collect 50 to 60 URLs
- store a source manifest

### Milestone 2: Ingestion and cleaning
- fetch pages
- extract readable content
- save cleaned text and metadata

### Milestone 3: Chunking and indexing
- chunk content by section
- embed chunks
- load into vector store

### Milestone 4: Search and Q&A
- semantic search endpoint
- grounded answer generation with citations
- basic UI

### Milestone 5: Production retrieval upgrade
- add BM25 plus vector hybrid retrieval
- add reranking on merged candidates
- implement explicit abstain behavior when support is weak
- move prompts and retrieval settings into versioned config files

### Milestone 6: Comparison workflow
- add framework comparison prompt flow
- support filtered retrieval across selected vendors

### Milestone 7: Evaluation and CI
- create a golden dataset of 50 to 200 manually verified questions
- build offline evaluation scripts
- measure faithfulness, relevance, and citation quality
- fail CI when evaluation scores regress below threshold

## Evaluation plan

Start with a small hand-written evaluation set early, then expand it into a golden dataset for regression testing.

Example evaluation questions:
- Which frameworks mention human approval or review loops?
- How is memory handled across LangGraph, CrewAI, and AutoGen?
- Which sources discuss multi-agent orchestration explicitly?
- What differences exist between OpenAI and Anthropic guidance on tool use?
- Which framework seems most workflow-oriented versus chat-oriented?

Success criteria:
- answers are grounded in retrieved evidence
- citations point to relevant sections
- retrieval is meaningfully source-diverse when needed
- comparison answers do not fabricate unsupported claims
- unsupported questions trigger abstain behavior instead of bluffing

Later evaluation layers should include:
- golden dataset coverage across core question types
- offline scoring for faithfulness and answer relevance
- citation quality checks
- CI regression gates tied to minimum quality thresholds

## What to postpone

Do not build these in v1:
- knowledge graphs
- autonomous agents inside the assistant
- broad internet crawling
- multi-hop query planning
- polished dashboards
- heavy observability integrations

## Recommended immediate next steps

1. create `docs/source-plan.md` with the exact 50 to 60 target URLs
2. choose backend language, vector store, and keyword retrieval strategy
3. create config files for prompts and retrieval settings
4. create the source manifest schema
5. implement page ingestion on a small 10-page pilot
6. validate chunk quality before scaling the crawl
7. add a small evaluation set before expanding the corpus
