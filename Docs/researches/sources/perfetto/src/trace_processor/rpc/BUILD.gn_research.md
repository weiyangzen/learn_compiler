# Research: sources/perfetto/src/trace_processor/rpc/BUILD.gn

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/rpc/BUILD.gn`
Purpose: build definition for trace-processor RPC, stdio server, optional HTTP server, WASM bridge, tests, and benchmarks. Important configuration points are the top-level `rpc` source set, conditional `trace_processor_rpc` static library, `stdiod`, optional `httpd`/`wasm_bridge`, and `query_result_serializer` tests/benchmarks. Integration role is the build hub for all remote-access surfaces of trace processor. Risks/study: many features are gated by build flags (`enable_perfetto_trace_processor_httpd`, `enable_perfetto_ui && is_wasm`, benchmarks), so runtime availability depends heavily on target config.
