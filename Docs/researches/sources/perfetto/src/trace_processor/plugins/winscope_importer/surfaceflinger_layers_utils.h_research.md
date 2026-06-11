# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_utils.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_utils.h`
- Purpose: inline utilities for interpreting SurfaceFlinger layer/display proto state.
- Important symbols: transform flag enum and helpers; `layer::IsRootLayer`, `IsHiddenByPolicy`, `GetBounds`, `GetCroppedScreenBounds`, `GetTransformMatrix`, `GetCornerRadii`; `display::MakeLayerStackSpaceRect`, `GetTransformMatrix`, `GetDisplaySize`.
- Dependencies: pbzero graphics/surfaceflinger protos and winscope geometry classes.
- Integration role: low-level semantic decoding reused by extractor, visibility, rect computations, and tests.
- Risks: transform reconstruction includes platform-specific fallback for deprecated proto encoding; mistakes here propagate widely; `IsHiddenByPolicy` hardcodes magic ids/flags.
- Study notes: display transform translation emulates platform `Transform::set`; corner-radii logic merges modern and legacy fields.
