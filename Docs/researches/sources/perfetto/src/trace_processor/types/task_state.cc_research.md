# Research: sources/perfetto/src/trace_processor/types/task_state.cc

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/types/task_state.cc`
- Purpose: kernel-version-aware decoding/encoding of Linux `sched_switch.prev_state` plus systrace text parsing.
- Important symbols: factory methods `FromRawPrevState`, `FromSystrace`, `FromParsedFlags`; version-aware constructor; `ToString`; `ToRawStateOnlyForSystraceConversions`.
- Dependencies/integration: relies on `VersionNumber`, `PERFETTO_DCHECK`, and the flag model defined in the header; bridges raw ftrace numbers, normalized parsed flags, and systrace text.
- Risks/study notes: logic intentionally guesses old kernels as 4.4; 4.14 handling depends on an assumed bugfix; `kIdle` is synthetic and normalized from raw combinations; invalid future flag layouts intentionally trip debug checks / mark state invalid.
