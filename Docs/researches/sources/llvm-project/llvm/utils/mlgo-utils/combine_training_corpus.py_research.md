# Research: sources/llvm-project/llvm/utils/mlgo-utils/combine_training_corpus.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/combine_training_corpus.py`
- Purpose: CLI entrypoint for combining multiple training corpora.
- Important symbols/config: `parse_args_and_run`, `--root_dir`, shared verbosity flags, delegates to `combine_training_corpus_lib.combine_corpus`.
- Dependencies: `mlgo.corpus.combine_training_corpus_lib`, `mlgo.corpus.flags`.
- Integration role: top-level script wrapper, duplicated in packaged module path.
- Risks: thin wrapper only; behavior depends entirely on library.
- Study notes: this file and `mlgo/corpus/combine_training_corpus.py` are functionally mirrored.
