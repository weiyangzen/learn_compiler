# Research: sources/llvm-project/polly/lib/External/isl/isl_ast_build.c

## Purpose

`isl_ast_build.c` owns the mutable AST-generation context used by isl while lowering schedule domains into AST nodes and expressions. It creates, copies, specializes, and restricts `isl_ast_build` objects; tracks the relationship between internal schedule dimensions and emitted loop dimensions; records generated, pending, and domain constraints; manages iterator ids, callback hooks, loop options, strides, fixed iterator values, schedule-tree band metadata, and isolate/separation options.

This file is the state-management half of AST generation. It does not build most syntax itself, but it supplies the contextual facts that expression and node builders use to simplify guards, bounds, calls, accesses, and callback-visible schedules.

## Important APIs/Data Structures

- `struct isl_ast_build` is declared in `isl_ast_build_private.h` and contains reference counting plus `domain`, `generated`, `pending`, `values`, `value`, `strides`, `offsets`, `schedule_map`, `internal2input`, callback pointers, `executed`, schedule-tree `node`, `loop_type`, and `isolated`.
- Creation and lifetime APIs include `isl_ast_build_from_context`, `isl_ast_build_alloc`, `isl_ast_build_copy`, `isl_ast_build_dup`, `isl_ast_build_cow`, and `isl_ast_build_free`.
- Context mutation APIs include `isl_ast_build_align_params`, `isl_ast_build_set_options`, `isl_ast_build_set_iterators`, the callback setters, `isl_ast_build_clear_local_info`, `isl_ast_build_set_loop_bounds`, `isl_ast_build_set_pending_generated`, `isl_ast_build_restrict`, `isl_ast_build_restrict_generated`, `isl_ast_build_replace_pending_by_guard`, and `isl_ast_build_increase_depth`.
- Schedule-space APIs include `isl_ast_build_need_schedule_map`, `isl_ast_build_get_schedule_map_multi_aff`, `isl_ast_build_get_schedule_map`, `isl_ast_build_get_space`, `isl_ast_build_get_schedule_space`, and `isl_ast_build_get_schedule`.
- Stride/fixed-value APIs include `isl_ast_build_detect_strides`, `isl_ast_build_include_stride`, `isl_ast_build_get_stride_constraint`, `isl_ast_build_get_stride_expansion`, `isl_ast_build_has_stride`, `isl_ast_build_get_stride`, `isl_ast_build_get_offset`, `isl_ast_build_has_affine_value`, and `isl_ast_build_has_value`.
- Schedule-tree and option APIs include `isl_ast_build_set_schedule_node`, `isl_ast_build_reset_schedule_node`, `isl_ast_build_get_option_domain`, `isl_ast_build_get_loop_type`, `isl_ast_build_extract_isolated`, `isl_ast_build_has_isolated`, `isl_ast_build_get_isolated`, and `isl_ast_build_get_separation_class`.
- Simplification APIs include `isl_ast_build_compute_gist_*`, `isl_ast_build_specialize*`, `isl_ast_build_substitute_values_union_map_domain`, `isl_ast_build_aff_is_nonneg`, `isl_ast_build_eliminate`, `isl_ast_build_eliminate_inner`, and `isl_ast_build_eliminate_divs`.

## Control Flow

An `isl_ast_build` usually starts from `isl_ast_build_from_context`: the input context is normalized with computed divs, used as `domain`, mirrored into `generated`, paired with a universe `pending`, and supplied with generated iterator ids. `isl_ast_build_init_derived` then initializes schedule-derived fields: unit strides, zero offsets, identity `values`, and identity `internal2input`.

During generation, callers extend or transform the context. `isl_ast_build_product` enters a new schedule space, either initializing a former parameter context or producting existing outer dimensions with a nested schedule domain. It updates `outer_pos`, iterator ids, `domain`, `pending`, `generated`, strides, offsets, values, `internal2input`, and embedded options. `isl_ast_build_insert_dim` inserts an internal schedule dimension and adjusts options or schedule-tree loop types. `isl_ast_build_scale_down` applies detected stride scaling to the current dimension and rewrites options and `internal2input`.

Loop-bound handling flows through `isl_ast_build_detect_strides`, `isl_ast_build_set_loop_bounds`, and `isl_ast_build_set_pending_generated`. `update_values` tests whether current bounds plus the build domain and stride constraint make the current iterator single-valued. If the value is a single affine expression, `build->values` records it and the current dimension is treated as eliminated for later schedule-map and simplification logic. Otherwise bounds and stride constraints are added to `domain`, `pending`, and `generated`.

External schedule spaces are mapped back to the internal representation when needed. `isl_ast_build_need_schedule_map` compares `depth`, total dimensions, and eliminated affine values. `isl_ast_build_get_schedule_map_multi_aff` builds and caches a projection from internal schedule dimensions to emitted loop dimensions by dropping inner and eliminated dimensions. `isl_ast_build_restrict`, `isl_ast_build_expr_from_set` in the companion expression file, and callback schedule queries depend on this map.

The tail of the file supports loop options and schedule-tree metadata. Options are extracted from `build->options` at `depth - outer_pos`, while schedule-tree loop types come from `build->loop_type` or isolate-specific band-member metadata. Isolate options are pulled through `internal2input` into the internal schedule space and cached in `build->isolated`.

## Dependencies

- Public isl headers: `isl/id.h`, `isl/val.h`, `isl/space.h`, `isl/map.h`, `isl/aff.h`, `isl/constraint.h`, `isl/union_set.h`, `isl/union_map.h`.
- Private/local headers: `isl_ast_build_private.h`, `isl_ast_private.h`, and `isl_config.h`.
- Heavily depends on isl set/map/affine ownership conventions (`__isl_take`, `__isl_give`, copy-on-write, reference-counted objects).
- Depends on schedule-tree APIs for band loop types and isolate options.

## Integration Points

- `isl_ast_build_expr.c` consumes the context for expression simplification, non-negativity checks, stride constraints, iterator ids, schedule-map pullbacks, and generated-constraint restriction.
- AST node builders use the callback setters, `executed` schedule state, loop-type option queries, isolate/separation-class extraction, and depth/space transformations while emitting loops, guards, marks, and user nodes.
- Public API users interact through build allocation, option/callback setters, schedule queries, and expression/call/access builders declared elsewhere.
- `isl_ast_build_private.h` exposes this file's private helpers to other isl AST-generation units, making field invariants shared across compilation units.

## Risks

- `build->values` drives both simplification and external/internal schedule projection. Incorrectly marking an iterator as affine-valued can remove a loop dimension or weaken constraints in later guards.
- `schedule_map` is cached and must be reset when `depth` or eliminated values change. Missed invalidation can expose wrong callback schedules or mis-pullback external sets.
- `internal2input` is deliberately freed after dimension insertion because a uniform mapping no longer exists. Later isolate handling must respect the `NULL` state.
- `pending`, `generated`, and `domain` are related but intentionally not always updated together. Callers must follow `set_loop_bounds` with `set_pending_generated` where required.
- Option rewriting in `options_insert_dim`, `embed_options`, and `scale_down` is dimension-sensitive and can silently misapply loop options if tuple names or positions drift.
- The code relies on isl ownership discipline. Error paths free taken objects; adding new paths without matching frees can produce leaks or use-after-free bugs.

## Test/Build Signals

- Build coverage should compile this file with the other isl AST units and validate private prototypes in `isl_ast_build_private.h`.
- Useful behavioral signals are AST-generation tests with fixed-value loops, eliminated loops, non-unit strides, nested schedule products, inserted schedule dimensions, and schedule-tree loop options.
- Callback-facing tests should exercise `isl_ast_build_get_schedule`, iterator naming, and generated schedule spaces after loop elimination.
- Option tests should cover `atomic`, `unroll`, `separate`, `separation_class`, and isolate options across nested bands and inserted dimensions.
- Guard/bounds tests should include unknown divs and current-depth div dependencies to exercise `isl_ast_build_eliminate*` and gist/specialization paths.
