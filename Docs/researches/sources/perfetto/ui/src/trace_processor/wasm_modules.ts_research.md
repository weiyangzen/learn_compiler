# Research: sources/perfetto/ui/src/trace_processor/wasm_modules.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/wasm_modules.ts`
- Purpose: Single source of truth for selecting the correct trace processor JS factory and `.wasm` asset based on Memory64 support.
- Important symbols/config: Exports `TraceProcessor64`, `TraceProcessor32`, `memory64Supported()`, `traceProcessorWasmUrl()`; caches feature detection result.
- Dependencies/integration/risk: Shared by main thread and worker to keep factory/asset choice consistent. The embedded wasm bytes are a hardcoded feature probe, so this file is ABI/build-tooling relevant.
