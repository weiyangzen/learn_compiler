# Research: sources/perfetto/protos/perfetto/trace/etw/BUILD.gn

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/etw/BUILD.gn`
Purpose: ETW proto build definition. Important config: sources come from `all_protos.gni`; standalone builds generate `etw.descriptor` rooted at `etw_event_bundle.proto`. Dependencies: `perfetto.gni`, `proto_library.gni`, and `all_protos.gni`. Integration role: packages Windows ETW trace schemas into the Perfetto build. Risks/study: descriptor generation only occurs under `perfetto_build_standalone`.
