# Research: sources/llvm-project/llvm/utils/lit/tests/googletest-format-respect-gtest-sharding-env-vars.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/googletest-format-respect-gtest-sharding-env-vars.py`
Checks that ambient `GTEST_TOTAL_SHARDS=1` and `GTEST_SHARD_INDEX=0` are preserved by lit’s gtest runner instead of being overwritten. Important output assertion is the exact `Script(shard)` environment line. Integration role is env-respect behavior in the gtest adapter.
