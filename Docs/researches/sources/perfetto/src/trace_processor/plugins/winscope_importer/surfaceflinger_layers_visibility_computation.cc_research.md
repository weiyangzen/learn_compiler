# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_visibility_computation.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_visibility_computation.cc`
- Purpose: computes per-layer visibility plus occlusion/coverage metadata and explanatory reason strings.
- Important symbols: helper predicates for hidden parent, empty buffer, effects, zero alpha, visible region, overlap/containment, opacity, display crop; `VisibilityComputation::Compute`, `IsLayerVisible`, `IsLayerVisibleInIsolation`, `GetVisibilityReasons`.
- Dependencies: layer/display helpers, geometry, string pool, pbzero color/region/transform data.
- Integration role: supplies `is_visible`, `visibility_reasons`, and blocking-layer ids for parser output and rect decisions.
- Risks: `IsHiddenByParent` and `layers_by_id_.find(...)->second` assume valid parent ids; `LayerContains` appears to read `layer.has_transform()` twice, so `transform_type_other` likely intended `other.has_transform()`; visibility rules are heuristic and tied to current platform behavior.
- Study notes: algorithm walks layers top-to-bottom, maintaining separate opaque/translucent seen sets so lower layers can be marked fully occluded, partially occluded, or merely covered.
