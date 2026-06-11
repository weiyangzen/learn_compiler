# Research: sources/llvm-project/llvm/utils/lit/tests/googletest-no-sharding.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/googletest-no-sharding.py`
High-level test for `--no-gtest-sharding`. It expects a single binary-level FAIL record, a non-sharded shard command without `GTEST_TOTAL_SHARDS`/`GTEST_SHARD_INDEX`, and the same subtest-level pass/skip/unresolved/fail accounting. Integration role is the no-sharding execution mode of the gtest adapter.
