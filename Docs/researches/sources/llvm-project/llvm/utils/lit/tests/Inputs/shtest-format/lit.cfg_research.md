# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-format/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-format/lit.cfg`
Core `ShTest` fixture for many shell-format tests. Important config includes target triple feature publication, an extra available feature `a-present-feature`, and `%{python}` substitution. Integration role is broad: requirements, unsupported/XFAIL expression handling, shell mode coverage, and XML output. Risk/study note: target triple and features are hard-coded because the tests match exact strings.
