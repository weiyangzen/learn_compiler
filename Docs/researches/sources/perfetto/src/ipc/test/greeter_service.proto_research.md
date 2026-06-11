# Research: sources/perfetto/src/ipc/test/greeter_service.proto

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/ipc/test/greeter_service.proto`
Purpose: end-to-end IPC service definition for codegen and integration testing. It intentionally uses package `ipc_test`, not `perfetto.*`, to flush namespace bugs in generated headers.

Important schema: `service Greeter` with `SayHello` and `WaveGoodbye`, both request/replying with `GreeterRequestMsg` / `GreeterReplyMsg`. Integration role: feeds the custom protoc plugin and generated stub/proxy used in `ipc_integrationtest.cc`. Risk/study note: because generator uses unqualified type names internally, this file is directly relevant to namespace correctness.
