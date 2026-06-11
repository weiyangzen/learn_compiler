# Research: sources/perfetto/ui/src/engine_bench/worker.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/engine_bench/worker.ts`
- Purpose: standalone worker used by the engine benchmark to measure `WasmBridge.initialize()` phases.
- Important symbols/config: `tWorkerStart`, `WasmBridge`, local `MessageChannel`, fallback `compileStreaming`, and posted message types `bench-marks` / `bench-error`.
- Dependencies/integration: uses the production `WasmBridge` instead of a mock, so startup measurements include real bridge initialization work.
- Risks/study notes: it never pushes RPC traffic, so it benchmarks initialization only. `useMemory64` is accepted in the message payload but unused in the worker logic.
