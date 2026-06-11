# Research: sources/perfetto/ui/src/engine/wasm_bridge.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/engine/wasm_bridge.ts`
- Purpose: JS-side bridge between worker messages and the Trace Processor wasm module.
- Important symbols/config: `REQ_BUF_SIZE = 32 MiB`, `initialize`, `onMessage`, `onReply`, stderr ring buffer, memory32/memory64 handling, and `wasmPtrCast`.
- Dependencies/integration: depends on generated wasm module wrappers (`TraceProcessor32/64`), `memory64Supported`, `MessagePort`, and specific exported C functions (`trace_processor_rpc_init`, `trace_processor_on_rpc_request`).
- Risks/study notes: request fragmentation is manual and essential for large RPC payloads. Error handling appends recent stderr for debugging. `wasmPtrCast` documents the signedness pitfall for 32-bit pointers crossing wasm/JS boundaries.
