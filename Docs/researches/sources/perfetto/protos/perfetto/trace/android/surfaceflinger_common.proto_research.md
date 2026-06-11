# Research: sources/perfetto/protos/perfetto/trace/android/surfaceflinger_common.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/surfaceflinger_common.proto`
Purpose: shared geometry/color/input/filter primitives for SurfaceFlinger-related protos. Key symbols: `RegionProto`, `SizeProto`, `TransformProto`, `ColorProto`, `InputWindowInfoProto`, `BlurRegion`, `ColorTransformProto`, `TrustedOverlay`, `BoxShadowSettings`, `BorderSettings`. Dependencies: imports `graphics/rect.proto`. Integration role: common building blocks for layers and transaction traces. Risks/study: several deprecated corner-radius fields remain alongside newer per-corner fields; some flags/types are raw ints rather than typed enums.
