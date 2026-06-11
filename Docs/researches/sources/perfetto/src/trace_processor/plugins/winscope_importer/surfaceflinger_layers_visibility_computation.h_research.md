# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_visibility_computation.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_visibility_computation.h`
- Purpose: declares visibility result shape and computation class.
- Important symbols: `VisibilityProperties`, cached reason `StringId`s, `opaque_layer_ids`/`translucent_layer_ids`.
- Dependencies: string pool, layer utilities, geometry.
- Integration role: standalone computation object invoked from the parser.
- Risks: stateful vectors mean one computation instance is single-use/order-sensitive.
- Study notes: comments clearly distinguish “visible in isolation” from occlusion-aware final visibility.
