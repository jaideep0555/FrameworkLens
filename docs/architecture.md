# Architecture

## Guiding idea

Start with a clean dense-retrieval MVP, but structure the system so hybrid retrieval, reranking, and evaluation gating can be added without tearing the project apart later.

## Phase 1 architecture

1. Source manifest
   - curated URL list and metadata
2. Ingestion
   - fetch approved pages
   - extract readable content
   - store raw and cleaned artifacts
3. Chunking
   - split by heading and section where possible
   - preserve source and section metadata
4. Indexing
   - generate embeddings
   - store vectors and metadata in a local vector store
5. Retrieval
   - top-k semantic retrieval over chunks
   - support metadata filters by source and topic
6. Answering
   - synthesize only from retrieved evidence
   - return citations with source title and URL
   - abstain when support is weak
7. Evaluation
   - run a small hand-checked benchmark early

## Planned upgrades

### Retrieval upgrade
- add BM25 or equivalent keyword retrieval
- merge dense and keyword candidates
- rerank merged candidates before generation

### Reliability upgrade
- version prompts and retrieval settings in config files
- add golden dataset regression checks
- fail CI when grounding or citation quality regresses

## Suggested top-level code boundaries

- `src/ingestion/`
- `src/retrieval/`
- `src/generation/`
- `src/evaluation/`

## Storage boundaries

- `data/raw/` for fetched source artifacts
- `data/processed/` for cleaned text and normalized metadata
- `data/eval/` for benchmark inputs and labels
- `outputs/reports/` for evaluation summaries and analysis outputs
