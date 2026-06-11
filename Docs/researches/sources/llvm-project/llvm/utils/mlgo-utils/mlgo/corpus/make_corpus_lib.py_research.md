# Research: sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/make_corpus_lib.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/make_corpus_lib.py`
- Purpose: library for discovering `.bc` files, copying them into a corpus tree, and writing a manifest.
- Important symbols/config: `BITCODE_EXTENSION = ".bc"`, `load_bitcode_from_directory`, `copy_bitcode`, `write_corpus_manifest`.
- Dependencies: `pathlib`, `os`, `shutil`, `json`.
- Integration role: implementation behind `make_corpus` tooling and tests.
- Risks: no deduplication or validation of duplicate relative paths; blindly copies and overwrites. Directory traversal is glob-based and recursive.
- Study notes: manifest always sets `"has_thinlto": False` and includes `global_command_override` from `default_args`.
