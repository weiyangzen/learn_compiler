# Research: sources/perfetto/src/profiling/perf/common_types.h

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/perf/common_types.h`
- Purpose: defines the internal data model for raw perf samples, queued unwind work, and completed unwound samples.
- Important symbols/config: `CommonSampleData`, `ParsedSample`, `UnwindEntry`, `CompletedSample`.
- Dependencies/integration: depends on Linux perf constants and `unwindstack` regs/frame/error types; these types bridge event reading, unwinding, and trace output.
- Risks/study notes: move-only semantics on `ParsedSample` and `CompletedSample` avoid expensive accidental copies; `follower_counts` models grouped perf counters alongside the timebase count.
