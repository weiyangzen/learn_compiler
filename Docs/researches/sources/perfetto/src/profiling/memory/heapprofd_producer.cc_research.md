# Research: sources/perfetto/src/profiling/memory/heapprofd_producer.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/heapprofd_producer.cc`
- Purpose: implements the tracing-service producer responsible for configuring profiling sessions, activating client processes, receiving unwound records, maintaining per-process state, and dumping profiles.
- Important symbols/config: `HeapprofdConfigToClientConfiguration`; `kHeapprofdDataSource`, `kUnwinderThreads = 5`, connection backoff constants, default/max shared-memory sizes, profiling signal `__SIGRTMIN + 4`; `HandleAllocRecord`, `HandleFreeRecord`, `DumpProcessState`, `ShutdownDataSource`, guardrail checks.
- Dependencies: tracing producer APIs, `SharedRingBuffer`, `HeapTracker`, `DumpState`, `UnwindingWorker`, system properties, process discovery helpers, guardrail helpers, pbzero profile protos.
- Integration role: this is the orchestrator between tracing configs and all lower-level pieces. It owns per-data-source `TraceWriter`, per-process `HeapTracker`, and the global `GlobalCallstackTrie`.
- Risks: many async state machines intersect here: tracing-service lifecycle, client socket handshake, unwinder worker callbacks, continuous dump timers, flush completion, and stop timeouts. Concurrent-session rejection is manual and mode-dependent. Shutdown paths intentionally drop stragglers after timeout.
- Study notes: in streaming mode, alloc/free records bypass `HeapTracker` and are written directly as `streaming_allocation`/`streaming_free`. In normal mode, symbol-prefix filtering mutates function names to `"FILTERED"` before bookkeeping. Startup vs signaled attachment is preserved via `from_startup`.
