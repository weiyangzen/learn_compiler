# Research: sources/perfetto/src/trace_processor/importers/common/clock_tracker_unittest.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/clock_tracker_unittest.cc`
Purpose: extensive behavioral coverage for clock graph conversion and multi-trace clock semantics.

Important symbols/configuration:
- Fixture initializes many context subsystems because clock tracking touches stats, metadata, import logs, machines, and trace-time state.
- Tests include forward/backward clock motion, multi-hop graph resolution, sequence-scoped clocks, cache correctness/invalidation, remote machine offsets, explicit trace-time/default clocks, deferred identity sync, and non-primary/shared-sync switching.

Dependencies/integration:
- Exercises `ClockTracker` against real `ClockSynchronizer` behavior rather than mocks.

Risks/study notes:
- This file is the best specification for intended semantics; comments explain tricky cases clearly.
- Coverage is broad enough that clock changes should be studied against these cases first.
- There is no visible dedicated test for import-log payload details, only conversion outcomes and cache hits.
