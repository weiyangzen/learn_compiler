# Research: sources/perfetto/src/trace_processor/importers/etm/etm_v4_stream.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/etm_v4_stream.cc`
Purpose: per-CPU AUX stream handler for ETM v4 data. It distinguishes raw TRBE-style data from framed ETR-style data, buffers framed fragments via `FrameDecoder`, groups chunks into sessions, and optionally emits an `etm_session` counter track at session start.
Integration: sits between perf AUX parsing and ETM chunk persistence. Risks/study notes: raw-data handling assumes a session already exists and `AddChunk` checks that; framed mode resets the frame decoder for every AUX record and treats data loss by index advancement only.
