# Research: sources/perfetto/src/trace_processor/plugins/tree_functions/tree_filter.h

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/tree_functions/tree_filter.h`
Purpose: declares the three tree filter scalar functions. Important symbols: `__intrinsic_tree_constraint`, `__intrinsic_tree_where_and`, `__intrinsic_tree_filter`. Integration role: pointer-based composition API for tree filtering. Risk/study note: variadic `TreeWhereAnd` intentionally accepts zero args and can produce NULL/no-op semantics.
