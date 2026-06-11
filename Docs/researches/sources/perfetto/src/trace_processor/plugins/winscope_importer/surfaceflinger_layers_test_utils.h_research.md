# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_test_utils.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_test_utils.h`
- Purpose: builder DSL for constructing synthetic `LayersSnapshotProto` test payloads.
- Important symbols: `Layer` fluent setters for color/buffer/bounds/flags/parent/z/etc.; `SnapshotProtoBuilder::Build` serializes `protos::gen::LayersSnapshotProto`.
- Dependencies: generated proto C++ classes, winscope geometry test helpers.
- Integration role: shared fixture support for extractor/utils/visibility tests.
- Risks: default auto-assigned ids are positional; `NullifyId()` intentionally omits `id` so tests must remember builder behavior.
- Study notes: helper explicitly covers both legacy `corner_radius` and newer `corner_radii/effective_radii` fields.
