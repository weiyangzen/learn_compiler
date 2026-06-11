# Research: sources/llvm-project/llvm/utils/lit/tests/googletest-format.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/googletest-format.py`
Main GoogleTest format integration test. It verifies shard command composition, random seed propagation, per-subtest reruns through `--gtest_filter`, stderr capture, failure text extraction from JSON, unresolved-result mapping, and final pass/skip/unresolved/fail counts. This is the primary contract test for lit’s gtest JSON ingestion path.
