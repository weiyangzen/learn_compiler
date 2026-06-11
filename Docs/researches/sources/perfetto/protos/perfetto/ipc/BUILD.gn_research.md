# Research: sources/perfetto/protos/perfetto/ipc/BUILD.gn

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/ipc/BUILD.gn`
Builds IPC service definitions from `consumer_port.proto`, `producer_port.proto`, and `relay_port.proto` with both `ipc` and `cpp` generators, and separately builds `wire_protocol.proto` with `zero` and `cpp`. Deps intentionally force `../common:cpp` and `../config:cpp` so generated `.ipc.h` can see generated `.gen.h` types. This file is the bridge between schema and Perfetto’s RPC/codegen toolchain.
