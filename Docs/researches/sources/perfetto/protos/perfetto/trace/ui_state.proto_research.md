# Research: sources/perfetto/protos/perfetto/trace/ui_state.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/ui_state.proto`
Purpose: lets UIs append visualization state to a trace. Important symbols: `timeline_start_ts`, `timeline_end_ts`, nested `HighlightProcess` with `pid` or `cmdline`. Integration role: `TracePacket.ui_state`. Risks/study: comments make clear this is UI convenience data, not canonical trace semantics.
