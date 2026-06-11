# Research: sources/perfetto/src/profiling/memory/client_api_unittest.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/client_api_unittest.cc`
- Purpose: tests the public C API against a fake locally constructed `Client`.
- Important cases: `NoClient` verifies reporting is false before session init; `ClientEnabledHeap` and `ClientAllHeaps` verify allocations reach shared memory when config matches explicitly or via `all_heaps`.
- Dependencies: same factory override pattern as benchmarks, `SharedRingBuffer`, `UnixSocketRaw`, public API, GoogleTest.
- Integration role: validates the client API layer separately from daemon/service plumbing.
- Risks surfaced: session teardown after server disconnect must flip later reports back to false.
- Study notes: the tests assert activity indirectly by checking `ringbuf->BeginRead()` rather than decoding the payload.
