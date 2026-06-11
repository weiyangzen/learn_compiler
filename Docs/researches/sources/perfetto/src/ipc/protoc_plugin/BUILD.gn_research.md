# Research: sources/perfetto/src/ipc/protoc_plugin/BUILD.gn

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/ipc/protoc_plugin/BUILD.gn`
Purpose: GN target for the custom protobuf IPC code generator executable `ipc_plugin`. It builds a host-side tool, not a runtime library.

Important configuration: `perfetto_host_executable("ipc_plugin")` with source `ipc_plugin.cc`; depends on shared host defaults, protobuf compiler library support, and `src/base`. Integration role: part of build-time stub generation for `.proto` service definitions. Risk/study note: runtime IPC code relies on generated outputs from this tool, so build availability matters.
