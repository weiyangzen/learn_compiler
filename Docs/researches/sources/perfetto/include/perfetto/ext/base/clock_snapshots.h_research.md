# Research: sources/perfetto/include/perfetto/ext/base/clock_snapshots.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/clock_snapshots.h`
- Declares `ClockReading`, `ClockSnapshotVector`, and `CaptureClockSnapshots()` for built-in clock-domain sampling.
- Integration likely supports trace clock snapshot emission, but only the API surface is visible here. Study note: `clock_id` is documented as matching protobuf builtin clock IDs.
