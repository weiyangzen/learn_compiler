# Research: sources/llvm-project/llvm/utils/mlgo-utils/tests/corpus/make_corpus_test.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/tests/corpus/make_corpus_test.py`
- Purpose: lit-executed Python tests for `make_corpus_lib`.
- Important symbols/config: checks recursive `.bc` discovery, copy behavior, and manifest content including `global_command_override`.
- Dependencies: `mlgo.corpus.make_corpus_lib`, lit `%python`, shell `ls`, `FileCheck`.
- Integration role: regression coverage for basic corpus creation helpers.
- Risks: tests are filesystem-structural only; no negative/error-path coverage.
- Study notes: discovered module paths are expected without the `.bc` suffix.
