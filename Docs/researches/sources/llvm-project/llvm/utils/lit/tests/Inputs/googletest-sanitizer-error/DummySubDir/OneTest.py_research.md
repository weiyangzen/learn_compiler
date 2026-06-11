# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-sanitizer-error/DummySubDir/OneTest.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-sanitizer-error/DummySubDir/OneTest.py`
Dummy gtest binary modeling the case where the JSON reports a passing subtest but the shard process exits nonzero, which lit interprets like a sanitizer/runtime failure. It lists one test, requires full sharding env, writes real JSON only for shard 0, and returns `exit_code = 1` after printing a passing run log. Integration role is verifying that lit can report both a passing subtest and a failing shard wrapper. Risk/study note: failure is synthetic and encoded only through the process exit code.
