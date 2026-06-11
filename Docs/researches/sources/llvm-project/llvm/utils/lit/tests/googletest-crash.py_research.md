# Research: sources/llvm-project/llvm/utils/lit/tests/googletest-crash.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/googletest-crash.py`
Tests gtest shard crash handling. It expects a shard-level FAIL, printed shard command, partial gtest output, absence of JSON output file, and final failed-test summary keyed by shard/subtest path. Integration role is robustness when a gtest shard crashes before producing JSON.
