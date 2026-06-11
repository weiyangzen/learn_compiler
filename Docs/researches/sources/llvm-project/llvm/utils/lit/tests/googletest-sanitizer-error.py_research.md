# Research: sources/llvm-project/llvm/utils/lit/tests/googletest-sanitizer-error.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/googletest-sanitizer-error.py`
High-level regression for the case where a gtest shard’s JSON says the subtest passed but the process exits 1. It checks that lit reports both one passed subtest and one failed shard-level test. Integration role is mapping nonzero shard exit to failure without losing successful subtests.
