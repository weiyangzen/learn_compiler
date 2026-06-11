# Research: sources/perfetto/src/base/clock_snapshots.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/clock_snapshots.cc`
- Purpose: captures a vector of clock readings for trace clock synchronization.
- Important symbols: `CaptureClockSnapshots`; Linux/Android-like builds sample multiple POSIX clocks, Apple/Windows/etc. fall back to wall time masquerading as boot/monotonic, and x86_64 adds `BUILTIN_CLOCK_TSC`.
- Dependencies/integration/risks/study notes: depends on `base::time` and builtin clock proto enums. If `clock_gettime` fails, the code only logs and still emits entries, so downstream code must tolerate zero/default timestamps.
