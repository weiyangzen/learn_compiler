# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-no-sharding/DummySubDir/OneTest.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-no-sharding/DummySubDir/OneTest.py`
Variant of the dummy gtest binary for `--no-gtest-sharding` coverage: discovery still requires `--gtest_list_tests`, but execution only requires `GTEST_OUTPUT` and always writes the full JSON once. Important details are the lack of `GTEST_TOTAL_SHARDS`/`GTEST_SHARD_INDEX` requirements and unconditional failing output for `subTestB`. It integrates with lit’s non-sharded gtest path and checks that a single binary invocation can still be exploded into per-subtest results. Risk/study note: same hand-authored JSON schema assumptions as the sharded version.
