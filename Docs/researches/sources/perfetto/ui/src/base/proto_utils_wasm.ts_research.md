# Research: sources/perfetto/ui/src/base/proto_utils_wasm.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/proto_utils_wasm.ts`
Purpose: browser-side proto<->textproto conversion using the same C++/WASM implementation as CLI/backend tooling. Important symbols: generic `pbToText()`, `textToPb()`, conversion APIs for `TraceConfig` and `TraceSummarySpec`, and `initWasmOnce()` singleton initialization. Dependencies/integration: pulls protobuf encoders from `../protos`, loads `proto_utils.wasm` via `assetSrc()`, instantiates Emscripten module `../gen/proto_utils`, and uses `Result`, UTF-8 helpers. Risks/study notes: all conversions share one fixed-size WASM buffer and throw/return errors when input exceeds it; ABI contract depends on exported C symbols like `proto_utils_buf_size` and `trace_config_pb_to_txt`.
