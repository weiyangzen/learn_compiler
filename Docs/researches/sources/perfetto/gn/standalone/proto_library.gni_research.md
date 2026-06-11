# Research: sources/perfetto/gn/standalone/proto_library.gni

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/proto_library.gni`
- Core GN template for protobuf generation. It accepts `.proto` sources, optional import dirs, descriptor-only mode, optional plugin execution, and can either emit generated `.pb.{h,cc}` plus a `source_set`, or only run an `action` for descriptors/plugins.
- Dependencies include `//gn/run_binary.py`, host/target `protoc`, `//gn:protobuf_lite`, plugin host labels, and `perfetto_use_system_protobuf`. Risks: behavior is highly mode-dependent (`generate_cc`, `generate_descriptor`, plugin variants), import/include propagation is subtle, and `generate_python` is explicitly unsupported in standalone builds.
