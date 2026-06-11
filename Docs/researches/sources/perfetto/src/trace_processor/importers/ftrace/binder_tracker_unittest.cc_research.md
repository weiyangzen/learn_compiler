# Research: sources/perfetto/src/trace_processor/importers/ftrace/binder_tracker_unittest.cc

Source group: `group-007506-47b39bdd4529`
Grouped report: `Docs/researches/groups/group-007506-47b39bdd4529_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/binder_tracker_unittest.cc`
- Purpose: unit tests for Binder transaction correlation and failure recovery behavior.
- Important coverage:
  - `RequestReply`: normal synchronous request/reply creates two slices and one flow, with expected durations on sender and receiver threads.
  - `Oneway`: verifies async Binder creates zero-duration send/receive slices plus a flow.
  - `RequestReplyWithCommands` and failure variants: exercises command/return-assisted stack cleanup across multiple failure points.
  - `OneWayWithCommands` and failure variants: validates one-way completion and error handling.
  - Helper `TidForSlice` maps slice rows back to thread tids through track/thread tables.
- Dependencies:
  - Builds a minimal in-memory `TraceProcessorContext` with `TraceStorage`, `MachineTracker`, `GlobalArgsTracker`, `ArgsTranslationTable`, `SliceTracker`, `SliceTranslationTable`, `ProcessTracker`, `TrackTracker`, `FlowTracker`.
  - Uses gtest/gmock only.
- Integration role: confirms tracker behavior against actual storage tables rather than mocks, so tests are close to trace-processor integration semantics.
- Risks:
  - Tests focus on stack cleanup and slice existence/duration, but not emitted args or lock tracking.
  - No visible coverage for unknown transaction IDs, duplicate events, or `TransactionAllocBuf`.
- Study notes:
  - `EXPECT_TRUE(binder_tracker->utid_stacks_empty())` is the key leak/invariant assertion across scenarios.
  - Durations are validated by checking `!= -1` in many cases, which ensures closure but not exact timing for failure paths.
