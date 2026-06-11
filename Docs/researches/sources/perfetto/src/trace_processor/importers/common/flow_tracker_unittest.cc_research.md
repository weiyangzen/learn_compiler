# Research: sources/perfetto/src/trace_processor/importers/common/flow_tracker_unittest.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/flow_tracker_unittest.cc`
Purpose: validates flow creation across explicit binding, pending-next-slice binding, nested slices, stepping, and timestamp-based direction correction.

Important symbols/configuration:
- Fixture wires `SliceTracker` begin callback to `FlowTracker::ClosePendingEventsOnTrack`.
- Tests show how flows interact with slice nesting and scoped slices.

Dependencies/integration:
- Uses real `SliceTracker`, `ArgsTranslationTable`, `SliceTranslationTable`, storage, and stats context.

Risks/study notes:
- This is the clearest spec for the pending-end behavior.
- The direction-correction test documents that earlier timestamp wins as `slice_out` even if the event call happened later.
