# Research: sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/combine_training_corpus_lib.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/combine_training_corpus_lib.py`
- Purpose: merges multiple corpus manifests into a single `corpus_description.json`.
- Important symbols/config: `_FILE_NAME = "corpus_description.json"`, `combine_corpus`, glob pattern `root_dir/*/corpus_description.json`.
- Dependencies: `glob`, `json`, `os`, `logging`.
- Integration role: shared implementation behind corpus-combination scripts and tests.
- Risks: assumes only `modules` may differ; any other mismatch raises `ValueError`. If no matching subcorpus manifests exist, it still writes an output with only `"modules": []`.
- Study notes: output module paths are namespaced by each subdirectory name, preserving origin.
