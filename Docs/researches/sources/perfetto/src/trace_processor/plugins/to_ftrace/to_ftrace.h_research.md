# Research: sources/perfetto/src/trace_processor/plugins/to_ftrace/to_ftrace.h

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/to_ftrace/to_ftrace.h`
Purpose: declares `SystraceSerializer`, `ToFtrace`, and plugin registration. Important symbols: cached `proto_id_to_arg_index_by_event_`, `UserData` bundling storage and serializer, and `kName = "TO_FTRACE"`. Integration role: separates reusable row-to-string serialization from SQL function plumbing. Risks: serializer state caches per-event arg mappings and owns a reusable cursor/writer, so it is connection-scoped and not obviously thread-safe. Study note: return type is a copied C string via `ScopedCString`.
