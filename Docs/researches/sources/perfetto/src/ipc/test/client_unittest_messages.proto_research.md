# Research: sources/perfetto/src/ipc/test/client_unittest_messages.proto

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/ipc/test/client_unittest_messages.proto`
Purpose: minimal proto schema for host/client unit tests. It defines request/reply payloads used by fake services.

Important schema: `RequestProto.data = 1`, `ReplyProto.data = 2`, with reply field number deliberately different to ensure tests do not accidentally depend on matching field IDs. Integration role: generates message classes for host/service invocation tests. Study note: `syntax = "proto2"` means field presence semantics are available.
