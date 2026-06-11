# Research: sources/llvm-project/llvm/utils/mlgo-utils/pyproject.toml

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/pyproject.toml`
- Purpose: packaging metadata for `mlgo-utils`.
- Important symbols/config: dynamic version from `mlgo.__version__`, console scripts `combine_training_corpus`, `extract_ir`, `make_corpus`, Python `>=3.8`.
- Dependencies: `setuptools`.
- Integration role: turns MLGO corpus utilities into installable Python command-line tools.
- Risks: dynamic timestamped version means wheel/version reproducibility depends on build time.
- Study notes: no package-data section here; package appears pure Python.
