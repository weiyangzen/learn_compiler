# Research: sources/perfetto/src/trace_processor/importers/etm/frame_decoder.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/frame_decoder.cc`
Purpose: thin wrapper around OpenCSD frame deformatter. `Init` attaches error logging and selects `OCSD_DFRMTR_FRAME_MEM_ALIGN`; `TraceDataIn` and `Attach` forward operations with status conversion.
Integration: shared decoder used to split framed ETR data into per-trace-stream payloads before handing them to `EtmV4Stream`. Study note: demux stats are retained internally via `demux_stats_`, but no visible reporting API is exposed here.
