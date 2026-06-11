# Research: sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/combine_training_corpus.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/combine_training_corpus.py`
- Purpose: packaged CLI entrypoint for combining training corpora.
- Important symbols/config: same as the repository-level wrapper: `--root_dir`, verbosity flags, `combine_training_corpus_lib.combine_corpus`.
- Dependencies: package-local library modules.
- Integration role: target of the `combine_training_corpus` console script in `pyproject.toml`.
- Risks: duplicated wrapper code must stay aligned with the top-level script copy.
- Study notes: functionality is library-driven; this file mostly exists for packaging.
