# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/per-test-coverage-by-lit-cfg/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/per-test-coverage-by-lit-cfg/lit.cfg`
`ShTest` fixture that optionally chooses external vs internal shell from a lit param, injects a preamble command using `%{python}` and `FileCheck`, and sets `lit_config.per_test_coverage = True`. Important integration point is that coverage is enabled from config rather than CLI. Risk/study note: it uses `eval()` on a parameter string for `execute_external`, which is acceptable here only because this is a controlled test fixture.
