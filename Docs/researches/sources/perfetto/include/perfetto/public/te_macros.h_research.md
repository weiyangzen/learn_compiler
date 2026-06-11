# Research: sources/perfetto/include/perfetto/public/te_macros.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/public/te_macros.h`
Main public C/C++ macro front-end for emitting high-level track events via the high-level ABI. Key symbols are `PERFETTO_TE`, event constructors (`SLICE_BEGIN/END`, `INSTANT`, `COUNTER`), extra-argument macros for counters/timestamps/tracks/debug args/flows/proto fields, nested-track helpers, and C++-only `PERFETTO_TE_SCOPED` RAII cleanup. Dependencies include `track_event_hl_abi.h`, `pb_utils.h`, and the generated proto field-number constants from public proto headers; integration role is bridging user callsites to `PerfettoTeHlEmitImpl` and related ABI data structs. Risks/study notes: many macros rely on compound literals and reinterpret-casts, so binary layout with ABI structs is critical; `PROTO_FIELDS`/`PROTO_TRACK` require field IDs from the right schema, and `SCOPED` explicitly forbids track params.
