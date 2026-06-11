# Research: sources/perfetto/src/protozero/filtering/message_filter_config.cc

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/message_filter_config.cc`
- Purpose: translates `TraceConfig::TraceFilter` generated config into a ready-to-use `MessageFilter`, including both bytecode and string filter chains.
- Important functions: `ConvertPolicy`, `ConvertSemanticTypeMask`, `LoadMessageFilterConfig`.
- Configuration behavior: loads base `string_filter_chain()` then `string_filter_chain_v54()`, replacing named rules when names collide; picks `bytecode_v2` if present else `bytecode`; loads optional `bytecode_overlay_v54`.
- Integration role: config-layer bridge between trace config protobufs and runtime filtering objects.
- Dependencies: generated `trace_config.gen.h`, Perfetto `Status`, `MessageFilter`, `StringFilter`.
- Risks: invalid policy enum or semantic type outside `SemanticTypeMask::kLimit` returns non-ok status; overlay loading failure is reported generically as invalid trace filter bytecode.
- Study notes: empty semantic-type list maps to `Unspecified()` rather than “all types”; this is an intentional matching rule.
