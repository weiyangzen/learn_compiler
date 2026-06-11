# Research: sources/llvm-project/llvm/utils/lit/tests/shtest-ulimit-nondarwin.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/shtest-ulimit-nondarwin.py`
Platform-gated integration test for `ulimit` options not supported on Darwin. It checks `RLIMIT_AS`, `RLIMIT_STACK`, and toggling `RLIMIT_FSIZE` between numeric and `unlimited`. Purpose is non-Darwin resource-limit builtin semantics.
