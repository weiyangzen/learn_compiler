# Research: sources/perfetto/src/trace_processor/importers/etm/etm_v4_stream.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/etm_v4_stream.h`
Purpose: declaration of the per-CPU ETM stream, implementing both perf’s `AuxDataStream` and OpenCSD’s `ITrcDataIn`. Key state is current session, stream activity, logical byte index, and temporary framed-data buffer.
Integration: attached to per-trace-stream IDs by the demultiplexer. Study note: comments document an important behavioral split between raw and framed ETM data formats.
