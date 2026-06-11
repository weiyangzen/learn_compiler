# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/trace_summary_node.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/trace_summary_node.ts`
- Purpose: terminal aggregation node that collects multiple `MetricsNode` inputs into a `TraceSummarySpec`, renders configuration details, and exports a self-contained textproto spec.
- Important symbols: `secondaryInputs` with min 1/unbounded max; `getAllMetricsNodes()` sorted by port index; `validate()` enforcing input type, non-empty metrics set, unique metric ID prefixes, and per-metric validity; `nodeSpecificModify()` accordion summary plus Export button; `showExportModal()` embedding query trees with `getStructuredQueries`/`buildEmbeddedQueryTree`; `getTraceSummarySpec()`.
- Dependencies: Mithril, generated `protos`, `MetricsNode`, `TraceSummaryResultsPanel`, `Accordion`, modal/code-snippet widgets, enum-label helpers, proto text conversion, and node-detail/doc widgets.
- Integration role: boundary between graph-authored metric templates and Perfetto trace-summary execution/export; it does not itself produce a structured SQL query.
- Risks: query embedding mutates `templateSpec.query` before export; uniqueness is enforced only on non-empty prefixes, so unnamed metrics can coexist but may be harder to distinguish; `getStructuredQuery()` being `undefined` means any generic pipeline expecting every node to emit SQL must special-case this node.
- Study notes: port order is meaningful and preserved into the final summary spec.
