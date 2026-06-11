# Research: sources/perfetto/src/trace_processor/plugins/tree_functions/tree_propagate.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/tree_functions/tree_propagate.cc`
Purpose: implements `__intrinsic_tree_propagate_down`, which applies one or more propagation specs to a tree transformer. Important symbols: `TreePropagateDown::Step` and `tree::ParsePropagateSpec`. Dependencies include `tree::PropagateSpec`, `TreeTransformer`, SQLite pointer passing, and result helpers. Integration role: another tree pipeline stage, likely for derived ancestor-based columns. Risks: all spec args must be text; underlying propagation semantics are delegated to `TreeTransformer` and not visible here; tree pointer is consumed once. Study notes: minimum arg count is 2 because at least one spec is required.
