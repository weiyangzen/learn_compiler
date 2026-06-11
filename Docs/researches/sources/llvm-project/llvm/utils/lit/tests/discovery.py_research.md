# Research: sources/llvm-project/llvm/utils/lit/tests/discovery.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/discovery.py`
Large top-level discovery regression test. It covers basic suite discovery, config-map discovery, direct-file inputs, `.py` site configs, exec-root/source-root decoupling, standalone-test constraints, multi-test-per-file discovery, in-tree exec-discovery recursion avoidance, and empty-input error cases. Dependencies are lit CLI behavior and `FileCheck`; integration role is essentially the discovery contract for lit. Study note: many checks are about exact debug diagnostics, so config load ordering matters.
