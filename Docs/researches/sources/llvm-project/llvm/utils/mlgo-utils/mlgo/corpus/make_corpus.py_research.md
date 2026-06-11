# Research: sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/make_corpus.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/make_corpus.py`
- Purpose: packaged CLI entrypoint for making a corpus from arbitrary bitcode.
- Important symbols/config: same `--input_dir`, `--output_dir`, `--default_args` surface as the top-level wrapper.
- Dependencies: `make_corpus_lib`.
- Integration role: console-script target `make_corpus`.
- Risks: duplicated wrapper code.
- Study notes: warning about provenance of training bitcode is emitted from `main`.
