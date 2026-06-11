# Research: sources/perfetto/ui/src/engine_bench/index.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/engine_bench/index.ts`
- Purpose: browser-page benchmark driver that repeatedly spawns workers, optionally shares a precompiled wasm module, and summarizes startup latencies.
- Important symbols/config: `WORKER_URL`, `WASM_URL`, `PHASE_ORDER`, `compiledModulePromise`, `runOne`, `summarise`, `renderTable`, `run`.
- Dependencies/integration: uses `Worker`, `WebAssembly.compileStreaming`, DOM controls from `bench.html`, and expects worker messages shaped as benchmark phase reports.
- Risks/study notes: runs sequentially by design to reduce wasm code-cache contention. Percentile calculation uses floor indexing, so `p95` is a discrete sample, not interpolated. `worker.postMessage` includes `useMemory64`, but the standalone worker currently only consumes `wasmModule`.
