# Project Memory

## Project identity

- Name: FrameworkLens
- Type: portfolio project
- Theme: production-style RAG for AI agent frameworks and agentic workflow analysis

## Why this exists

- Build one strong, recruiter-friendly portfolio project instead of scattering effort.
- Focus on a domain that is timely, technically rich, and realistic to build in phases.
- Show disciplined retrieval, grounding, citations, evaluation, and comparison workflows.

## Current scope

- Corpus focus: official documentation and high-signal technical guides for:
  - LangGraph
  - AutoGen
  - CrewAI
  - LlamaIndex
  - OpenAI
  - Anthropic
- Current corpus plan: about 50 to 60 pages total.
- First milestone: define a 10-page pilot source list.

## Current system direction

- Start with section-aware ingestion, cleaning, chunking, embeddings, and dense retrieval.
- Keep the architecture ready for later hybrid retrieval, reranking, citation-backed abstention, and CI-based evaluation gating.
- Treat this as a serious production-style build, not a toy demo.

## Durable decisions so far

- This project is the best first portfolio build for the current job-search phase.
- Scope should stay narrow and high quality rather than expanding into broad crawling.
- Official docs come first. Blog posts only if technically substantive.
- The repo should be organized early around docs, configs, data, source code, tests, outputs, and backlog so the build can scale cleanly.

## Immediate next steps

1. Finalize the 10-page pilot source list.
2. Choose backend language, vector store, and retrieval stack.
3. Create initial retrieval and prompt config files.
4. Implement ingestion and validate chunk quality on the pilot set.
5. Add a small hand-checked evaluation set before scaling the corpus.
