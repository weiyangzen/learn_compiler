# Research: sources/perfetto/src/trace_processor/importers/proto/active_chrome_processes_tracker_unittest.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/active_chrome_processes_tracker_unittest.cc`
- Purpose: unit-tests the data-loss heuristic for Chrome active process tracking.
- Coverage: no metadata/descriptors, no descriptors, inexact match at threshold, too-large timestamp diff, extra descriptors, and terminated-process behavior.
- Dependencies/integration: uses gtest/gmock and local equality operator for `ProcessWithDataLoss`.
- Study notes: tests document the intended ±200 ms matching rule and the “terminated process becomes reliable after next snapshot” behavior.
