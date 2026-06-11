# Research: sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/extract_ir_lib.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/extract_ir_lib.py`
- Purpose: library for discovering object files and extracting embedded command-line and bitcode artifacts into an MLGO corpus.
- Important symbols/config: `TrainingIRExtractor`, `should_include_module`, `get_thinlto_index`, loaders for compile commands, lld params, directories, local ThinLTO, Bazel aquery, `run_extraction`, `write_corpus_manifest`.
- Dependencies: `llvm-objcopy`, filesystem, `multiprocessing`, `subprocess`, `json`, regex, `pathlib`, `shutil`.
- Integration role: core implementation behind `extract_ir` tooling and tests.
- Risks: compile-command parsing uses naive `split()` on `"command"` strings, so shell quoting is not preserved. `_extract_clang_artifacts` asserts single-line `.cmd` content. `write_corpus_manifest` uses `"<UNSPECIFIED>"` override for local ThinLTO, which callers must understand semantically.
- Study notes: extraction path differs sharply by ThinLTO mode: distributed copies object-embedded sections plus an index referenced from the command line, local copies `*.3.import.bc` and `*.thinlto.bc` files directly.
