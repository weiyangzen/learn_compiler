# Research: sources/perfetto/test/fake_producer.h

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/fake_producer.h`
Purpose: public interface for the reusable test fake producer. Important API: connection with optional producer-supplied SHM/arbiter, startup and normal batch production, manual `RegisterDataSource/CommitData/Sync/ActivateTrigger`, and test-only `unix_socket_fd()`. Dependencies: producer IPC interfaces, `TraceWriter`, generated `TestConfig`, and thread checker. Integration role: abstraction layer consumed by tests instead of reimplementing producers. Study note: startup tracing support is a first-class feature here, not an afterthought.
