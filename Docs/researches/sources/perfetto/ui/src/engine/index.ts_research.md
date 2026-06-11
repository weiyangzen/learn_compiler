# Research: sources/perfetto/ui/src/engine/index.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/engine/index.ts`
- Purpose: web worker entrypoint for the trace processor bridge.
- Important symbols/config: singleton `wasmBridge` and `selfWorker.onmessage` expecting `{port, wasmModule}`.
- Dependencies/integration: frontend initializes the worker once, sharing a precompiled wasm module and a `MessagePort`; all later RPC bytes flow through the port managed by `WasmBridge`.
- Risks/study notes: worker bootstrap is intentionally minimal; message shape is assumed rather than runtime-validated.
