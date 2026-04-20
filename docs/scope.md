# Scope

## Project goal

Build a production-style retrieval-augmented assistant for analyzing AI agent frameworks, orchestration patterns, memory models, and tool-use workflows across official documentation and technical guides.

## In scope

- curated source ingestion from approved sources
- content cleaning and normalization
- section-aware chunking
- embeddings and vector indexing
- grounded question answering with citations
- framework comparison across selected sources
- retrieval quality and answer-quality evaluation
- architecture designed to support later hybrid retrieval and reranking

## Out of scope for v1

- broad internet crawling
- knowledge graphs
- autonomous browsing agents inside the app
- multi-hop planner orchestration
- polished dashboards
- heavy observability integrations

## Corpus scope

Primary sources:
- LangGraph
- AutoGen
- CrewAI
- LlamaIndex
- OpenAI
- Anthropic

Target shape:
- 10-page pilot first
- then 25 pages
- then roughly 50 to 60 pages total

## Product expectations

The system should:
- answer from retrieved evidence only
- expose citations clearly
- abstain when support is weak
- support source-aware comparison workflows
- remain configurable as retrieval strategy evolves
