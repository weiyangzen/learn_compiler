# Research: sources/llvm-project/llvm/utils/mlgo-utils/tests/corpus/extract_ir_test.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/tests/corpus/extract_ir_test.py`
- Purpose: lit-executed Python tests for `extract_ir_lib`.
- Important symbols/config: covers compile-command parsing, command generation, lld params, directory scanning, local ThinLTO discovery/extraction, Bazel aquery loading, filter regexes, and ThinLTO index extraction.
- Dependencies: `mlgo.corpus.extract_ir_lib`, lit setup, temporary directories/files.
- Integration role: primary regression net for path construction and input-discovery logic in the extraction library.
- Risks: several comments contain typos (`CHECK-LLD-PARMAS`, `FileChceck` in a comment), though only actual `RUN:` lines affect execution. Tests do not exercise `run_extraction` multiprocessing or real `llvm-objcopy`.
- Study notes: the local ThinLTO tests model the suffix conventions `.3.import.bc` and `.thinlto.bc` explicitly.
