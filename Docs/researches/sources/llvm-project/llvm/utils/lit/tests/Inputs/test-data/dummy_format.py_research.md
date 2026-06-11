# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/test-data/dummy_format.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/test-data/dummy_format.py`
Custom `FileBasedTest` that loads INI-backed metrics and uses `lit.Test.toMetricValue` to convert `int`, `float`, and `str` values, with assertions checking the returned metric classes/formatters. Integration role is validating lit’s generic metric conversion and output handling for normal test-level metrics. Risk/study note: like the micro variant, it uses `eval()` on fixture data.
