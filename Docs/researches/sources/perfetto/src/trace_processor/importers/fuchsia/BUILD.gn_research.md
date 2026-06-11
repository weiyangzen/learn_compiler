# Research: sources/perfetto/src/trace_processor/importers/fuchsia/BUILD.gn

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/fuchsia/BUILD.gn`
- Purpose: GN build graph for the Fuchsia trace importer subset, split into `minimal`, `full`, `fuchsia_record`, and `unittests`.
- Important symbols/configuration: `minimal` exports only `fuchsia_trace_utils.h` plus `:fuchsia_record`; `full` adds parser/tokenizer/utils implementation and depends on sorter, tables, types, common importer code, and proto importer pieces; `perfetto_unittest_source_set("unittests")` pulls in many zero-copy proto targets and explicitly depends on `../ftrace:full` and `../proto:*`.
- Dependencies/integration: shows the Fuchsia importer is layered so low-level record/util logic can be built without the full parser/tokenizer. Test target is cross-importer and exercises interop with proto/ftrace modules.
- Risks/study notes: only sources named here are part of this subset’s build; adding new Fuchsia importer files requires touching the appropriate source set.
