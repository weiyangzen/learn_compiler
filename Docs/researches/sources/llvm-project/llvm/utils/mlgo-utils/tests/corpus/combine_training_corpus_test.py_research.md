# Research: sources/llvm-project/llvm/utils/mlgo-utils/tests/corpus/combine_training_corpus_test.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/tests/corpus/combine_training_corpus_test.py`
- Purpose: lit-executed Python tests for corpus combination behavior.
- Important symbols/config: inline test functions dispatched from `__main__`, `RUN:` setup blocks, `FileCheck` prefixes covering normal combine, empty-folder tolerance, extra-file ignore, and mismatched-corpus error.
- Dependencies: `mlgo.corpus.combine_training_corpus_lib`, lit `%python`, `FileCheck`, Linux requirement.
- Integration role: regression coverage for manifest merge semantics.
- Risks: not a conventional unittest/pytest module; behavior relies on manual function dispatch and lit harness.
- Study notes: tests verify only `modules` and `has_thinlto` behavior; they do not inspect logging output.
