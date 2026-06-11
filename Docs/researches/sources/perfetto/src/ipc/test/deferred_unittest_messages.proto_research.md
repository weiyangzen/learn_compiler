# Research: sources/perfetto/src/ipc/test/deferred_unittest_messages.proto

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/ipc/test/deferred_unittest_messages.proto`
Purpose: simple proto backing deferred async-result tests. It only models an integer/string payload.

Important schema: `TestMessage.num = 1`, `TestMessage.str = 2`. Integration role: used to verify typed `AsyncResult<TestMessage>` accessors plus auxiliary FD metadata carried outside protobuf. Study note: the FD is not in the proto; tests show it is transport-side metadata on `AsyncResult`.
