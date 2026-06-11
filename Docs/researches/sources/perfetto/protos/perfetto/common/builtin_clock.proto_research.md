# Research: sources/perfetto/protos/perfetto/common/builtin_clock.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/builtin_clock.proto`
- Purpose: canonical enum for built-in clock domains in Perfetto traces.
- Important symbols: `BuiltinClock` values for realtime/monotonic/boottime/TSC/perf/trace-file, with `reserved 7, 8` and `BUILTIN_CLOCK_MAX_ID = 63`.
- Integration role: trace timestamp interpretation and clock snapshot conversion logic.
- Risks: comments describe nontrivial fallback behavior for trace time clock selection; numeric ids are format-critical.
- Study notes: `TRACE_FILE` is the documented default synthetic trace timeline, not merely a transport detail.
