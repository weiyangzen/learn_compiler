# Research: sources/llvm-project/llvm/utils/mlgo-utils/make_corpus.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/make_corpus.py`
- Purpose: CLI entrypoint for creating a corpus from arbitrary `.bc` files.
- Important symbols/config: `--input_dir`, `--output_dir`, `--default_args`; delegates to `make_corpus_lib`.
- Dependencies: `mlgo.corpus.make_corpus_lib`.
- Integration role: wrapper for standalone/script-tree usage.
- Risks: warns that resulting corpus may not represent the right training stage; no validation beyond library behavior.
- Study notes: mirrored by `mlgo/corpus/make_corpus.py`.
