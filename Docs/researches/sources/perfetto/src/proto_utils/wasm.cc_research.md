# Research: sources/perfetto/src/proto_utils/wasm.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/proto_utils/wasm.cc`
WASM bridge exposing the proto conversion utilities to JavaScript via Emscripten. It uses a single static 16 MiB exchange buffer `wasm_buf`; pb-to-text writes plain text back into the buffer, while text-to-pb prefixes success/failure status in byte `0` and stores either proto bytes or an error string after it. Exported C symbols cover buffer access plus TraceConfig and TraceSummarySpec conversions. Risks are fixed buffer size, shared global mutable buffer, and ad hoc ABI encoding that callers must honor exactly.
