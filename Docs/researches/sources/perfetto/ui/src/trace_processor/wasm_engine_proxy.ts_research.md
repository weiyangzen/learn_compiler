# Research: sources/perfetto/ui/src/trace_processor/wasm_engine_proxy.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/wasm_engine_proxy.ts`
- Purpose: `EngineBase` implementation backed by a dedicated worker running the wasm trace processor.
- Important symbols/config: `warmupWasmWorker`, idle worker reuse, shared `precompiledWasmModule`, `WasmEngineProxy` with `MessageChannel`, `assetSrc('engine_bundle.js')`, `traceProcessorWasmUrl()`.
- Dependencies/integration/risk: Depends on worker lifecycle and main-thread wasm precompilation for startup latency reduction. Risk points are worker reuse semantics, no transfer list for protobuf buffers, and termination-only disposal.
