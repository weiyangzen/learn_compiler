# Research: sources/perfetto/src/shared_lib/producer.cc

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/shared_lib/producer.cc`
Purpose: shared-library producer-side initialization and trigger activation wrappers.

- Important symbols: `perfetto::shlib::ResetForTesting`, `PerfettoProducerBackendInitArgs{Create,SetShmemSizeHintKb,Destroy}`, `PerfettoProducerInProcessInit`, `PerfettoProducerSystemInit`, `PerfettoProducerActivateTriggers`.
- Dependencies: producer ABI header, `perfetto::Tracing`, backend type constants, internal `TracingMuxerImpl`, test reset helpers.
- Integration role: exposes simple C entry points for initializing tracing backends and raising triggers, plus a test-only reset hook that also clears shlib TLS caches.
- Risks: `ResetForTesting` assumes no active tracing operations; misuse outside controlled tests could race with internal global state. Trigger list parsing expects a null-terminated array.
- Study notes: backend init only sets `backends` and `shmem_size_hint_kb` from visible code.
