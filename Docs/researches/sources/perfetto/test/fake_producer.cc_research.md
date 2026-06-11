# Research: sources/perfetto/test/fake_producer.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/fake_producer.cc`
Purpose: reusable test producer implementation for many integration tests and benchmarks. Important symbols: `FakeProducer::Connect`, `OnConnect`, `StartDataSource`, `ProduceStartupEventBatch`, `ProduceEventBatch`, `Flush`, `SetupFromConfig`, `EmitEventBatchOnTaskRunner`, and startup reservation ID `kStartupTargetBufferReservationId`. Dependencies: IPC producer client, shared-memory arbiter, trace writer, `TestConfig` proto, and low-level client internals for `unix_socket_fd()`. Integration role: central deterministic event source used across tests, including startup tracing and trigger activation. Risks/study notes: `OnDisconnect` is fatal, rate limiting is wall-clock based, and payload generation assumes `message_size_ > 1`.
