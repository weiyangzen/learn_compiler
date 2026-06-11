# Research: sources/perfetto/gn/proto_library.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/proto_library.gni`
Major proto-generation abstraction layer defining `protozero_library`, `protozero_cpp_library`, `ipc_library`, optional `perfetto_grpc_library`, and the higher-level `perfetto_proto_library` multi-generator template. Important behavior includes translating `@TYPE@` dependencies, generating a `source_set` metadata target for generators, controlling plugin labels/suffixes, and handling descriptor generation. This file is central to Perfetto’s codegen pipeline; the main risk is complexity across build modes and generator types, especially dependency remapping and config propagation.
