# Research: sources/perfetto/src/trace_processor/importers/etm/frame_decoder.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/frame_decoder.h`
Purpose: declaration of the frame deformatter wrapper. Exposes `Init`, `TraceDataIn`, and `Attach`.
Integration: owned by the ETM stream demultiplexer. Risks/study notes: the API surface is deliberately minimal, so any richer frame-level stats or controls would need extension here.
