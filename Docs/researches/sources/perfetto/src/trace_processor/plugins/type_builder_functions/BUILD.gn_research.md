# Research: sources/perfetto/src/trace_processor/plugins/type_builder_functions/BUILD.gn

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/type_builder_functions/BUILD.gn`
Purpose: build rule for low-level typed object builders. Important config: SQLite-enabled source set with deps on intrinsic type definitions, storage, plugin, and engine layers. Integration role: packages type-construction intrinsics used elsewhere, including optional symbolization support through deps. Risk: broad dependency surface reflects many pointer-returned pseudo-types.
