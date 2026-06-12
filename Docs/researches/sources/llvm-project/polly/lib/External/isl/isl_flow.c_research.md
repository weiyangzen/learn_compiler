# Research: sources/llvm-project/polly/lib/External/isl/isl_flow.c

## Purpose

`isl_flow.c` implements isl dependence/dataflow analysis for memory access relations. It accepts sink accesses, must sources, may sources, optional kills, and either a schedule map or schedule tree, then computes must/may dependences and sink accesses with no source.

## Important APIs and Data Structures

- `struct isl_restriction` and `isl_restriction_*()` describe optional user restrictions around lexicographic maximization.
- `struct isl_access_info` stores one sink map, source maps, ordering callbacks, optional coscheduling callback, and optional restriction callback.
- `struct isl_flow` stores per-source dependence maps plus `must_no_source` and `may_no_source`.
- Public legacy APIs include `isl_access_info_alloc()`, `isl_access_info_add_source()`, `isl_access_info_set_restrict()`, `isl_access_info_compute_flow()`, `isl_flow_foreach()`, and `isl_flow_get_no_source()`.
- `struct isl_union_access_info` stores union-map sinks, must sources, may sources, kills, and either `isl_schedule` or `schedule_map`.
- `struct isl_union_flow` stores union-level `must_dep`, `may_dep`, `must_no_source`, and `may_no_source`.
- Public union APIs include `isl_union_access_info_from_sink()`, setters/getters for sources/kills/schedules, `isl_union_access_info_compute_flow()`, `isl_union_flow_get_*()`, YAML print/read helpers, and `isl_union_map_compute_flow()`.

## Control Flow

The legacy path wraps the sink with accessed data dimensions in `access_info_compute_flow_core()`. If there are no must sources, `compute_mem_based_dependences()` computes may dependences by intersecting source/sink access equality with schedule-before constraints. If there are must sources, `compute_val_based_dependences()` scans nesting levels from inner to outer, uses `last_source()` and `restricted_partial_lexmax()` to find lexicographically last definite sources, moves superseded dependences through `intermediate_sources()`, accounts for coscheduled accesses in `handle_coscheduled()`, and records may accesses that can intervene.

The union-map schedule path aligns parameters, prepends schedule dimensions to each access with `isl_union_access_info_introduce_schedule()`, iterates each sink map in `compute_flow()`, converts matching array accesses to `isl_access_info`, runs the core solver, and then drops schedule dimensions. The schedule-tree path collects scheduled accesses at leaves, uses shared schedule ancestors in `before_node()`, treats accesses in the same leaf as coscheduled, and calls `compute_single_flow()` for every sink. Kills are temporarily added as must sources and later filtered out by `isl_union_flow_drop_kill_source()`.

## Dependencies

This file depends on isl value, space, set, map, union set/map, flow, schedule-node, stream, printer, sort, and YAML helpers. It uses many map/set transformations such as wrap/unwrap, range/domain products, currying, factor projection, lexicographic comparisons, partial lexmax, parameter alignment, and schedule traversal.

## Integration Points

Polly and isl clients use this file through `isl/flow.h` to compute dependences from access relations. YAML read/print support integrates with isl textual flow format. The schedule-tree branch integrates with `isl_schedule_node` traversal, while the schedule-map branch supports older `isl_union_map_compute_flow()` callers.

## Risks

Dependence precision depends on correct schedule-level semantics: odd levels mean textual order and even levels mean loop-level ordering. Wrapped map shapes are intricate, especially `[schedule -> domain] -> data` transformations and later schedule projection. Coscheduled accesses intentionally demote must dependences to may dependences; mistakes can make dependence results unsound. User restriction callbacks can filter lexmax input/output and must return spaces compatible with the internal wrapped representation.

## Test and Build Signals

Build signals are successful compilation of isl flow APIs and template includes. Useful tests exercise must-only, may-only, mixed must/may, empty sinks, multivalued sink accesses, kills, schedule-map and schedule-tree inputs, YAML round trips, coscheduled same-leaf accesses, and restriction callbacks that return none/empty/input/output restrictions.
