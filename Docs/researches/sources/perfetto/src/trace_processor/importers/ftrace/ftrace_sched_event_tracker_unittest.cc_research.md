# Research: sources/perfetto/src/trace_processor/importers/ftrace/ftrace_sched_event_tracker_unittest.cc

Source group: `group-007508-1ddf596208ba`
Grouped report: `Docs/researches/groups/group-007508-1ddf596208ba_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/ftrace_sched_event_tracker_unittest.cc`
Purpose: focused unit tests for core `FtraceSchedEventTracker` behavior around sched slice creation/duration and thread/process association updates.

Important symbols/configuration:
- Test fixture manually builds a minimal `TraceProcessorContext` with storage plus trackers required by `FtraceSchedEventTracker`.
- `InsertSecondSched` verifies that the second `sched_switch` closes the first sched slice, assigns thread name, and yields expected duration.
- `InsertThirdSched_SameThread` exercises repeated alternation between two threads and checks cumulative row count, durations, and reuse of the same `utid`.
- `UpdateThreadMatch` verifies that later `ProcessTracker::UpdateThread` association still leaves the thread/process tables in a consistent state after scheduler events.

Dependencies:
- Relies on real `TraceStorage`, `ProcessTracker`, `CpuTracker`, `SchedEventTracker`, `EventTracker`, and `StatsTracker`; this is closer to an integration-style unit test than a pure mock-based test.

Integration role:
- Validates the most critical contract of the scheduler importer: sched events must produce stable thread identities and correctly bounded `sched_slice_table` entries.
- Also demonstrates the minimum context wiring required for this tracker to operate.

Risks:
- Coverage is narrow: no compact sched paths, no stats/mismatch handling, no invalid task state handling, and no raw `ftrace_event_table` verification.
- Tests assume specific storage row ordering and implicit `utid` allocation, which is useful but somewhat brittle if storage internals change.

Study notes:
- Good entry point for understanding expected scheduler semantics before reading implementation.
- The fixture setup clarifies which context services are essential versus incidental for this tracker.
