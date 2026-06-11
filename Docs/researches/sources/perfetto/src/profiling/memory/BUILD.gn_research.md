# Research: sources/perfetto/src/profiling/memory/BUILD.gn

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/memory/BUILD.gn`
- Purpose: build graph for heapprofd daemon, clients, preload libraries, support libraries, tests, fuzzers, and benchmarks.
- Important configuration: gates on `enable_perfetto_heapprofd`; defines `heapprofd`, `heapprofd_main`, Android-only `heapprofd_client` and bionic hook exports, standalone/preload clients, shared wire/ring-buffer/client/daemon libraries, unit/integration tests, and fuzzers. Async-safe logging flags are carefully applied for code injected into arbitrary processes.
- Dependencies/integration: daemon depends on common profiling utilities (`callstack_trie`, `interning_output`, `producer_support`, `profiler_guardrails`, `unwind_support`) plus profiling config/trace protos and IPC producer code.
- Risks/study notes: this file captures critical platform split: Android in-process client code must avoid allocating/logging unsafely, while standalone/Linux preload variants use different factories and linker version scripts.
