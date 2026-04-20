# MVP Spec

## Project
FrameworkLens

## Project type
Portfolio project

## Goal
Build a production-style RAG system for analyzing AI agent frameworks and agentic workflow patterns across official documentation and technical guides.

## Phase alignment

### Phase 1: Foundations
- curated source ingestion
- cleaned text extraction
- section-aware chunking
- dense embedding pipeline
- vector retrieval
- grounded Q&A with citations

### Phase 2: Production readiness
- BM25 plus vector hybrid retrieval
- reranking over merged candidates
- explicit abstain behavior when support is insufficient
- prompt and retrieval config versioning

### Phase 3: Evaluation and CI/CD
- golden dataset of 50 to 200 verified questions
- offline evaluation scripts
- faithfulness, relevance, and citation-quality checks
- regression gating in CI

## Non-goals for v1
- autonomous browsing agents
- broad internet crawling
- knowledge graphs
- polished analytics dashboards
- multi-hop planner orchestration

## Must-have v1 behaviors
- answer from retrieved evidence only
- cite source title and URL
- expose retrieved chunks for inspection
- support source filtering
- support comparison across selected frameworks

## Retrieval architecture

### Initial retrieval
- dense embeddings over section-aware chunks
- top-k semantic retrieval

### Planned retrieval upgrade
- BM25 keyword retrieval over cleaned chunk text
- hybrid merge with dense retrieval candidates
- reranking pass over combined candidates

## Safety and grounding
- if evidence is weak or contradictory, decline to answer fully
- never present unsupported claims as established facts
- always show the sources used for synthesis

## Evaluation target
The system should eventually be tested against a curated benchmark of realistic user questions covering:
- orchestration
- memory
- tool use
- human-in-the-loop
- multi-agent workflows
- vendor comparison
