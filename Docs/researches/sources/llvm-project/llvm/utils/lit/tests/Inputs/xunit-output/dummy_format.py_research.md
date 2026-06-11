# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/xunit-output/dummy_format.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/xunit-output/dummy_format.py`
Custom `FileBasedTest` for XUnit output tests. It builds a result from INI data, optionally appends `required_feature` to `test.requires`, and parses numeric metrics via `eval()`. Integration role is validating XUnit handling of passes, unsupported tests, excluded tests, feature-gated tests, and XML escaping. Risk/study note: `eval()` is again fixture-only and not production-safe.
