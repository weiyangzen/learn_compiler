# Research: sources/perfetto/src/traceconv/utils.h

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/utils.h`
- Purpose: declares shared helpers plus the output writer abstraction.
- Important configuration: `kProgressChar` changes for WASM because `fflush()` behavior differs; `DeflateTraceWriter` shape is compile-time dependent on `PERFETTO_ZLIB`.
