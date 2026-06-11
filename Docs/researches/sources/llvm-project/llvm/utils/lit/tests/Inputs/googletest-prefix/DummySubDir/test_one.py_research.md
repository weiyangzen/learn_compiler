# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-prefix/DummySubDir/test_one.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-prefix/DummySubDir/test_one.py`
Another dummy gtest binary, but designed to be discovered by filename prefix instead of suffix. Runtime behavior mirrors the sharded harness except shard selection keys off `GTEST_TOTAL_SHARDS == "1"` rather than shard index, so it can simulate a single visible binary under no-sharding mode. It exists to validate prefix-based discovery plus JSON result parsing. Risk/study note: the shard condition is test-specific and not realistic gtest behavior.
