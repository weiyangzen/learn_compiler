# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-crash/DummySubDir/OneTest.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-crash/DummySubDir/OneTest.py`
Fake gtest executable: lists tests on `--gtest_list_tests`, requires sharding/json env vars at run time, emits partial stdout/stderr, crashes for shard 0, and writes empty JSON only for other shards. It exercises crash reporting when a shard fails before producing usable JSON.
