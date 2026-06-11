# Research: sources/perfetto/src/trace_processor/plugins/tree_functions/tree_filter.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/tree_functions/tree_filter.cc`
Purpose: implements a small filter-expression object model and applies it to `TreeTransformer`. Important symbols: `StringOperatorToOp`, `FilterConstraint`, `FilterConstraints`, `TreeConstraint`, `TreeWhereAnd`, and `TreeFilter`. Dependencies include dataframe ops, `OwnedSqlValue`, string/operator extraction helpers, and `tree::TreeTransformer`. Integration role: enables SQL macros to build tree filters in stages via pointer-valued function results, then apply them to a tree. Risks: only `AND` is supported; `FILTER_CONSTRAINTS` pointer must be supplied, so null/no-op handling is encoded via returning NULL from `TreeWhereAnd`; operator mapping is a closed string set, case-sensitive except as passed. Study notes: copying into `OwnedSqlValue` is essential because SQLite text/blob memory is ephemeral; tree pointer consumption is single-use.
