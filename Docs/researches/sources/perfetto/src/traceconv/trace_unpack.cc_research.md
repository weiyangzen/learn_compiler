# Research: sources/perfetto/src/traceconv/trace_unpack.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/trace_unpack.cc`
- Purpose: utility to expand compressed trace packets into a plain serialized trace.
- Important flow: reads the entire input stream into memory, calls `trace_processor::DecompressTrace`, then writes the unpacked bytes via `TraceWriter`.
- Risk/study notes: explicitly “naive” and memory-heavy; suited for manual workflows, not large-trace streaming.
