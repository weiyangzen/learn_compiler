# Research: sources/perfetto/src/trace_processor/plugins/etm_iterate_range/BUILD.gn

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/etm_iterate_range/BUILD.gn`
Builds ETM instruction-range iteration similarly to `etm_decode_chunk`, with importer-specific header and dependency only when ETM import is enabled. The build shape indicates a feature-gated virtual table over decoded instruction bytes.
