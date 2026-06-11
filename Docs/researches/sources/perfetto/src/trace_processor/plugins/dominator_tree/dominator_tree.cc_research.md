# Research: sources/perfetto/src/trace_processor/plugins/dominator_tree/dominator_tree.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/dominator_tree/dominator_tree.cc`
Implements `__intrinsic_dominator_tree` via the Lengauer-Tarjan algorithm: `Graph` stores DFS/tree/semi-dominator state, `Forest` provides link/eval/path compression, and `Final` converts the computed dominator tree into a `Dataframe`. Integration is through an aggregate registration with `StringPool`; study notes are the iterative, non-recursive implementations for large graphs and the explicit error on graphs where DFS from root reaches only the root.
