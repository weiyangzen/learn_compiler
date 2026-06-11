# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-format-respect-gtest-sharding-env-vars/DummySubDir/OneTest.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-format-respect-gtest-sharding-env-vars/DummySubDir/OneTest.py`
Comprehensive fake gtest: lists tests, requires sharding/output env vars, writes structured JSON with pass/fail/skipped/unresolved cases, and when unsharded emits stdout/stderr plus nonzero exit for one failing test. It exercises `GoogleTest.execute()` handling of env overrides, failure extraction, skipped tests, unresolved results, and random seed propagation.
