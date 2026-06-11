# Research: sources/perfetto/src/trace_processor/importers/common/event_tracker_unittest.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/event_tracker_unittest.cc`
Purpose: basic test that counter insertion writes expected rows.

Important symbols/configuration:
- Fixture initializes storage, stats, process/track/cpu trackers, and `EventTracker`.
- `CounterDuration` inserts several counters on one CPU-frequency track and checks timestamps/values.

Dependencies/integration:
- Uses `TrackTracker` and `tracks::kCpuFrequencyBlueprint`.

Risks/study notes:
- Coverage is narrow: no pending-upid resolution, fallback track behavior, or args callback testing in this visible file.
- Still useful as a minimal sanity check for counter table writes.
