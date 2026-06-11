# Research: sources/perfetto/protos/perfetto/trace/android/surfaceflinger_layers.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/surfaceflinger_layers.proto`
Purpose: SurfaceFlinger layer snapshot, patch, and legacy trace-file format. Key symbols: `LayersTraceFileProto` with magic number, `LayersSnapshotProto`, ProtoVM-oriented `LayersPatchProto`, `LayerProto`, `DisplayProto`, `HwcCompositionType`, and many nested geometry/buffer structs. Dependencies: imports `surfaceflinger_common.proto`, `graphics/rect.proto`, and `graphics/corner_radii.proto`. Integration role: canonical structured SF layer tree for Winscope and incremental patch merging. Risks/study: very large schema with many deprecated fields and stringified enum-like values (`dataspace`, `pixel_format`); patches require careful delete/add/modify handling by IDs.
