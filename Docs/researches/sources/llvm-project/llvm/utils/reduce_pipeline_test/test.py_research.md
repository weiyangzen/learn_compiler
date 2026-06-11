# Research: sources/llvm-project/llvm/utils/reduce_pipeline_test/test.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/reduce_pipeline_test/test.py`
- Purpose: unittest suite for `reduce_pipeline.py` using `fake_opt.py`.
- Important symbols/config: `getFinalPasses`, five tests covering minimal pass retention, edge ordering, expansion behavior, pruning empty pass managers, and `--dont-remove-empty-pm`.
- Dependencies: `subprocess`, `unittest`, sibling reducer and fake opt scripts.
- Integration role: regression tests for the reducer’s algorithmic behavior and output contract.
- Risks: hardcoded relative script paths assume execution from repository root or compatible cwd.
- Study notes: expected final output is parsed from the last stdout line, so reducer output format matters to tests.
