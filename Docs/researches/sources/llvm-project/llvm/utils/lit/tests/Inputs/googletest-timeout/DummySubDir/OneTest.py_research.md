# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-timeout/DummySubDir/OneTest.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/googletest-timeout/DummySubDir/OneTest.py`
Purpose-built gtest fixture for per-test timeout behavior. Discovery exposes `QuickSubTest` and `InfiniteLoopSubTest`; execution requires sharding plus a pre-seeded `GTEST_FILTER`, then either writes quick JSON output or spins forever. Integration role is validating lit’s timeout enforcement around gtest subtests rather than whole binaries. Risk/study note: the infinite loop is a busy-spin, so it deliberately consumes CPU.
