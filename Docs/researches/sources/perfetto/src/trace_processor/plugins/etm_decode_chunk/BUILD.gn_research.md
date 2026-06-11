# Research: sources/perfetto/src/trace_processor/plugins/etm_decode_chunk/BUILD.gn

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/etm_decode_chunk/BUILD.gn`
Builds the ETM decode-chunk plugin, always compiling the stub/header plus `etm_decode_trace_vtable.cc`, and conditionally adding the vtable header/importer dependency when `enable_perfetto_etm_importer` is enabled. This split matches the compile-time no-op fallback in the implementation.
