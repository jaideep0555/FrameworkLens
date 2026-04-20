# Next Steps

## Immediate

1. Lock the first 10 pilot URLs.
2. Choose backend language.
3. Choose vector store.
4. Choose initial embedding model.
5. Define retrieval config shape.
6. Define source manifest schema.
7. Build ingestion on the pilot set.
8. Review chunk quality before scaling.
9. Add a 10 to 20 question hand-checked evaluation set.

## Soon after

- add BM25 or equivalent keyword retrieval
- define reranking insertion point
- create regression-style evaluation scripts
- add comparison-oriented prompt flow

## Guardrails

- keep source set curated
- prefer official docs first
- avoid crawling junk pages
- do not overbuild the UI before retrieval quality is proven
