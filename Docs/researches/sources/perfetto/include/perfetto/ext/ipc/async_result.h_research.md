# Research: sources/perfetto/include/perfetto/ext/ipc/async_result.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/ipc/async_result.h`
Purpose: result wrapper for asynchronous IPC replies. Important symbols: `AsyncResult<T>`, `Create()`, `success()`, `has_more()`, `fd()`, and ownership of an optional protobuf message plus optional transferred FD. Dependencies/integration: constrained to `ProtoMessage` subclasses and used by `Deferred<T>` callbacks. Risks/study: success is encoded by presence of `msg_`, and streaming replies use `has_more`, so callback code must handle partial/multi-message lifecycles.
