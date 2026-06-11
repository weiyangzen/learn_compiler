# Research: sources/perfetto/src/trace_processor/importers/common/clock_converter.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/clock_converter.cc`
Purpose: post-parse helper that converts trace timestamps into REALTIME or MONOTONIC based on clock snapshot rows already stored.

Important symbols/configuration:
- `MaybeInitialize` lazily builds per-clock `Timeline` maps from `clock_snapshot_table`.
- `FromTraceTime` converts using the nearest surrounding snapshots, clamping to avoid going backward in the target clock.
- `TimeToStr` formats nanoseconds since epoch into UTC ISO-like text.

Dependencies/integration:
- Reads from `TraceStorage::clock_snapshot_table` after import is complete.
- Uses built-in clock ids from proto enums.

Risks/study notes:
- Initialization is one-shot; later clock snapshot inserts would not be seen.
- Backward-moving clocks are handled conservatively with `min(prev extrapolation, next snapshot)`.
- `gmtime` is used directly; thread-safety is platform-dependent, though typical TP usage is likely single-threaded here.
