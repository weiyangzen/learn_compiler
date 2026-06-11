# Research: sources/perfetto/src/trace_processor/rpc/wasm_bridge.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/rpc/wasm_bridge.cc`
Purpose: thin Emscripten bridge exposing trace processor RPC entrypoints to JS/TS workers. It owns a global `Rpc` instance and a JS-sized request buffer.

Important symbols/configuration: `trace_processor_rpc_init` installs `OutOfMemoryHandler`, allocates `Rpc` and `g_req_buf`, and registers a JS callback via `SetRpcResponseFunction`; `trace_processor_on_rpc_request` forwards buffered request bytes into `Rpc::OnRpcRequest`. `EMSCRIPTEN_KEEPALIVE` makes the C exports visible. `main()` is intentionally inert so Emscripten exports `callMain`.

Dependencies/integration: depends on `src/trace_processor/rpc/rpc.h` and Emscripten runtime. JS is expected to write requests into the returned buffer and copy response bytes in its callback path.

Risks/study notes: global singleton state means no re-init isolation and no teardown path; buffer size is caller-chosen, so oversize requests rely on JS discipline; OOM handling intentionally aborts to match UI expectations.
