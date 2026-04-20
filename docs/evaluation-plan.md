# Evaluation Plan

## Objective
Measure whether the assistant stays grounded, retrieves relevant evidence, and avoids unsupported answers as the system evolves.

## Phase 1
Start with a small hand-checked question set of 10 to 20 questions.

## Phase 2
Expand to a golden dataset of 50 to 200 manually verified questions with:
- expected source documents
- expected evidence themes
- unacceptable unsupported claims

## Metrics
Track at least:
- faithfulness
- answer relevance
- context precision or retrieval quality
- citation usefulness
- abstain quality on unsupported questions

## Tooling
Potential tools:
- Ragas
- custom retrieval diagnostics
- simple scorecard scripts for citation coverage

## CI policy
Once the benchmark is stable:
- run offline evaluation in CI
- compare scores against baseline thresholds
- fail the build if quality regresses beyond agreed limits

## Example regression checks
- faithfulness stays above threshold
- citation coverage stays above threshold
- unsupported questions do not get confident fabricated answers
