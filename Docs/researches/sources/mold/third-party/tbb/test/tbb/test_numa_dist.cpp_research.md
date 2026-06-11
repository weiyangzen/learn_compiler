# Research: sources/mold/third-party/tbb/test/tbb/test_numa_dist.cpp

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_numa_dist.cpp`
- Purpose/coverage: Windows-only internal NUMA/processor-group distribution test that checks how TBB spreads workers within the master thread’s processor group, overflows into other groups, and scales to all processors or double the processor count.
- Key symbols/integration/risk notes: `numa` snapshots processor-group topology via `GetMaximumProcessorGroupCount`/`GetActiveProcessorCount`; `TestNumaDistribution` uses `global_control`, `task_arena`, `parallel_for`, ETS, and `SpinBarrier` to record `PROCESSOR_NUMBER`. Risks are high platform dependence, assumptions about Windows ideal-processor placement, and brittle equality checks if OS scheduling policy changes.
