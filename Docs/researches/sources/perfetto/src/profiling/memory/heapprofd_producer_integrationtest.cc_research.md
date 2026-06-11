# Research: sources/perfetto/src/profiling/memory/heapprofd_producer_integrationtest.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/heapprofd_producer_integrationtest.cc`
- Purpose: integration test that spins up an in-process tracing service and heapprofd producer thread, then verifies the producer can survive tracing-service restart and reconnect.
- Important symbols: `TracingServiceThread`, `HeapprofdThread`, `TraceConsumer`, `StartHeapprofdTrace`, `CreateHeapprofdClient`, `Restart` test.
- Dependencies: IPC tracing service/consumer hosts, thread task runners, tmp socket paths, `Client`, `UnhookedAllocator`, GoogleMock.
- Integration role: specifically tests producer reconnection logic (`OnDisconnect` -> `Restart` -> reconnect/register data source) rather than heap profiling data correctness.
- Risks: restart sequencing depends on async propagation and socket file removal/recreation; the test uses sync points to reduce but not eliminate timing coupling.
- Study notes: this test creates a real connected heapprofd client mainly to ensure the producer has active state when the service disappears.
