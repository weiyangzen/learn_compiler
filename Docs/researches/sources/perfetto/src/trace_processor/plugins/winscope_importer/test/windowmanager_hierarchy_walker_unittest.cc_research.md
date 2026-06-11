# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/test/windowmanager_hierarchy_walker_unittest.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/test/windowmanager_hierarchy_walker_unittest.cc`
- Purpose: tests `WindowManagerHierarchyWalker` extraction behavior across many proto shape variants.
- Important coverage: root-only and nested hierarchies, display/window/task/activity/token/task-fragment branches, sibling ordering, invalid child proto detection, task/window-state naming overrides, rect extraction, and proto pruning.
- Dependencies: sample proto generator, pbzero decoders for validation, string pool, GTest.
- Integration role: specification for hierarchy flattening logic used elsewhere in Winscope window-manager ingestion.
- Risks: walker implementation is not visible here, so this file is mainly a behavior contract; malformed/cyclic deeper cases are not shown.
- Study notes: helper checks ensure extracted pruned protos have children stripped, implying storage is optimized for leaf-local inspection.
