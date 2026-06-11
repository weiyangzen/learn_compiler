# Research: sources/perfetto/include/perfetto/ext/ipc/basic_types.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/ipc/basic_types.h`
Purpose: foundational IPC type aliases and constants. Important symbols/config: `ProtoMessage`, `ServiceID`, `MethodID`, `ClientID`, `RequestID`, `kUseTCPSocket`, `kIPCBufferSize`, and IPC-local `kInvalidUid`. Dependencies/integration: bridges IPC code with `protozero::CppMessageObj` and platform build flags. Study note: `kIPCBufferSize = 128 KiB` is an important transport contract because oversized messages auto-disconnect.
