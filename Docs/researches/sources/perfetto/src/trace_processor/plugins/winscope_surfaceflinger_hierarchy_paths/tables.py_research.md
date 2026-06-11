# Research: sources/perfetto/src/trace_processor/plugins/winscope_surfaceflinger_hierarchy_paths/tables.py

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_surfaceflinger_hierarchy_paths/tables.py`
Purpose: defines the static output table `__intrinsic_winscope_surfaceflinger_hierarchy_path`. Important columns are `snapshot_id`, `layer_id`, and `ancestor_id`, giving one row per `(snapshot, layer, ancestor)` path element. Integration role is a query helper for hierarchy traversal without recursive SQL over layer parents. Risks/study: schema stores only ids, so consumers need other winscope tables to recover names or attributes.
