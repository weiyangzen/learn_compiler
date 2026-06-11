# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/pbtxt_import.ts

Source group: `group-007590-18066662f054`
Grouped report: `Docs/researches/groups/group-007590-18066662f054_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/pbtxt_import.ts`
- Purpose: imports pbtxt metric/query specs into a Data Explorer graph by converting protobuf structures into serialized nodes, then reusing `deserializeState` to build runtime nodes.
- Important symbols/configuration: module-global `importNodeCounter`; layout constants `NODE_GAP_Y`, `METRIC_CHAIN_GAP_X`, `START_X`, `START_Y`; `parsePbtxtToState`, `buildNodesFromTemplateSpec`, `decomposeStructuredQuery`, `decomposeMultiSource`, `decomposeJoin`, `decomposeAddColumns`, and the proto-to-node-state helper maps.
- Dependencies: `protos`, `traceSummarySpecToPb`, `deserializeState`, `NodeType`, `singleNodeOperation`, `Trace`, and `SqlModules`.
- Integration role: this is effectively an import compiler. It translates `TraceSummarySpec`, `TraceMetricV2TemplateSpec`, and `TraceMetricV2Spec` into the same serialized graph shape used by JSON export/import, which minimizes duplicate runtime construction logic.
- Source/query handling coverage: tables, simple slices, raw SQL, nested/shared queries, time ranges, interval intersect, join, union, add-columns, filter-to-intervals, create-slices, counter-to-intervals, filter-in, group-by/aggregation, select columns, order-by, limit/offset, and experimental filter groups.
- Notable implementation details: `chainNode` omits layout for `singleNodeOperation` nodes so they dock instead of floating; `parsePbtxtToState` builds shared-query maps and can synthesize a `TraceSummary` node when multiple metrics are imported; `detectAndWrapPbtxt` heuristically wraps standalone template/spec snippets; `buildSimpleSlicesFilters` preserves glob constraints as `FilterNode` state.
- Conversion helpers: filter ops, aggregation ops, unit/polarity enums, and metric/dimension metadata are all normalized into UI/node state strings. `decomposeFilterGroup` chooses between structured filter nodes and freeform SQL fallback depending on complexity.
- Risks: `importNodeCounter` is global mutable state; repeated or concurrent imports depend on reset discipline. `detectAndWrapPbtxt` is heuristic and may misclassify arbitrary pbtxt. `protoFilterToSql` and freeform filter-group generation do manual SQL string assembly with minimal escaping logic. Several imported state shapes rely on `deserializeState` understanding legacy or graph-level connection fields correctly. Unsupported source cases degrade to placeholder SQL nodes, which preserves importability but loses structure.
- Study notes: `decomposeStructuredQuery` is the best entry point for understanding the importer. When debugging fidelity problems, compare the generated `SerializedGraph` shape against the expectations encoded in `json_handler_unittest.ts`.
