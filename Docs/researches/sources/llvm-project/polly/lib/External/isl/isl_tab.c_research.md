# Research: sources/llvm-project/polly/lib/External/isl/isl_tab.c

## Purpose

`isl_tab.c` implements ISL's core simplex-style tableau engine for basic maps and sets. It maintains affine equality rows, slack variables for inequalities, non-negativity state, implicit equality and redundancy discovery, rollbackable mutations, sample values, div insertion, basic map synchronization, and low-level LP queries used by higher-level polyhedral optimizers.

The implementation is inspired by the Simplify theorem prover tableau design. A tableau row expresses one variable or constraint as an affine expression over column variables. The sample point assigns zero to all column variables and uses row constants for row variables; most operations preserve non-negativity of active non-negative rows unless the tableau is marked empty.

## Important APIs And Data Structures

- `isl_tab_alloc`, `isl_tab_free`, `isl_tab_dup`, and `isl_tab_product` allocate, release, clone, and combine tableaus. They initialize row/column mappings, undo sentinels, matrix dimensions, and metadata such as `rational`, `empty`, `M`, `cone`, `n_dead`, and `n_redundant`.
- `isl_tab_extend_cons`, `isl_tab_extend_vars`, `isl_tab_allocate_con`, `isl_tab_insert_var`, `isl_tab_add_row`, and private `drop_row`/`drop_col` manage dynamic row, column, constraint, and variable storage.
- `isl_tab_pivot` is the central algebraic operation. It swaps a row variable and a column variable, normalizes row denominators, substitutes the pivot row through all other rows, updates row/column ownership, and opportunistically detects obvious redundant rows.
- Constraint construction APIs include `isl_tab_add_ineq`, `isl_tab_add_eq`, `isl_tab_add_valid_eq`, `isl_tab_relax`, `isl_tab_unrestrict`, `isl_tab_select_facet`, and `isl_tab_shift_var`.
- Analysis APIs include `isl_tab_detect_implicit_equalities`, `isl_tab_make_equalities_explicit`, `isl_tab_detect_redundant`, `isl_tab_restore_redundant`, `isl_tab_is_equality`, `isl_tab_is_redundant`, `isl_tab_ineq_type`, `isl_tab_min`, `isl_tab_is_constant`, and `isl_tab_detect_constants`.
- Conversion and synchronization APIs include `isl_tab_from_basic_map`, `isl_tab_from_basic_set`, `isl_tab_from_recession_cone`, `isl_basic_map_update_from_tab`, `isl_basic_set_update_from_tab`, `isl_tab_track_bmap`, `isl_tab_track_bset`, and `isl_tab_peek_bset`.
- Rollback APIs use `struct isl_tab_undo`: `isl_tab_snap`, `isl_tab_rollback`, `isl_tab_clear_undo`, `isl_tab_need_undo`, `isl_tab_push`, `isl_tab_push_var`, `isl_tab_push_basis`, and callback/sample undo helpers.
- The file relies on `struct isl_tab` and `struct isl_tab_var` from `isl_tab.h`. `row_var` and `col_var` encode variables as non-negative indices into `tab->var` and constraints as bitwise-complemented indices into `tab->con`.

## Control Flow

Tableau construction starts with allocation and then adds equalities before inequalities. `isl_tab_from_basic_map` creates capacity for dimensions and constraints, imports equalities with private `add_eq`, imports inequalities with `isl_tab_add_ineq`, stops early if `empty` becomes true, and optionally tracks a copy of the source basic map.

Adding a row first calls `isl_tab_allocate_con`, then rewrites the input affine form in terms of the current column variables. If a source variable is already basic, `isl_tab_add_row` folds the variable's row expression into the new row using denominator lcm/gcd arithmetic. If the big parameter mode is enabled, coefficients are adjusted to account for the internal shifted representation.

Adding an inequality marks the new constraint non-negative, detects obvious redundancy, then calls `restore_row` to pivot until the sample value is non-negative or infeasibility is established. Adding an equality is stricter: it may add paired inequalities to tracked `bmap`, normalizes the sign, checks whether the equality can be satisfied via `sign_of_max`, then pivots the equality into a column and kills that column to record a zero variable.

Pivot selection is split across `find_pivot`, `pivot_row`, and directional helpers such as `to_row`, `to_col`, `sign_of_max`, `sign_of_min`, `at_least_zero`, `at_least_one`, and `isl_tab_min_at_most_neg_one`. These routines search active non-redundant rows and non-dead columns, respect non-negativity constraints, and use lexicographic comparisons when the big parameter `M` is present.

Implicit equality detection marks eligible non-negative variables, asks whether their maximum can be positive or at least one, and then either closes rows with `close_row` or cuts a variable to a hyperplane with `cut_to_hyperplane`. Redundancy detection follows the dual question: can the constraint variable reach negative values, or at most `-1` for integer tableaus? Constraints that cannot do so are marked redundant.

Rollback is snapshot-based. Once `isl_tab_snap` is called, mutating operations push typed undo records. `isl_tab_rollback` walks records back to the snapshot, undoing flags, allocations, relax/unrestrict operations, tracked basic-map changes, basis changes, sample changes, callbacks, and inequality-to-equality reorderings.

## Dependencies

The implementation depends on ISL internals: `isl_ctx_private.h`, `isl_mat_private.h`, `isl_vec_private.h`, `isl_map_private.h`, `isl_seq.h`, `isl_int.h`, and generated/basic-map conversion helpers included as `bset_to_bmap.c` and `bset_from_bmap.c`.

It uses ISL allocation/error helpers (`isl_alloc_array`, `isl_realloc_array`, `isl_die`, `isl_assert`), arbitrary precision integer operations through `isl_int_*`, matrix/vector primitives, basic map/set mutation functions, LP result enums from `<isl/lp.h>`, and configuration flags from `isl_config.h`.

## Integration Points

The file is the implementation backing the tableau declarations in `isl_tab.h`. It feeds basic-map simplification by making implicit equalities explicit, dropping redundant constraints, and storing integer samples. It also supports PILP/lexicographic optimization code by exposing pivoting, row addition, samples, div insertion, rollback, constant detection, and low-level minimum queries.

Tracked `bmap` integration is delicate. When `tab->bmap` is set, additions to the tableau are mirrored into the basic map and undo records are emitted so rollback can remove corresponding equalities, inequalities, or divs. `isl_tab_make_equalities_explicit` also reorders `tab->con` to match basic-map equality promotion semantics.

## Risks

The main correctness risk is invariant drift among `mat`, `var`, `con`, `row_var`, `col_var`, `n_dead`, and `n_redundant`. Many operations physically swap rows or columns while keeping cross-reference arrays synchronized.

Rollback correctness is another high-risk area. Each mutating path that can run after a snapshot must push the right undo record in the right order, especially for combined changes such as bmap updates, div insertion, redundant row marking, and equality promotion.

Integer versus rational behavior is intentionally different. Several checks use strict `-1`, `0`, or denominator comparisons for integer tableaus and direct sign checks for rational tableaus. Off-by-one mistakes here would change feasibility, redundancy, and cut classification.

Big parameter mode affects sign and comparison logic by treating the parameter coefficient lexicographically before the ordinary constant. Code that forgets the `2 + tab->M` offset or the special sign handling can silently corrupt PILP behavior.

The file mutates input coefficient arrays temporarily in cone construction and equality/inequality insertion paths. Those swaps are restored locally, but callers must respect ownership and mutation conventions.

## Test And Build Signals

This is C code compiled as part of Polly's bundled ISL. Build signals should include successful compilation of the ISL/Polly subtree with warnings enabled because many APIs are annotated `WARN_UNUSED` and rely on internal prototypes from `isl_tab.h`.

Behavioral tests should exercise basic-map construction, equality import, inequality import, redundant constraint removal, implicit equality detection, rollback after snapshots, div insertion, `isl_tab_min`, integer sample extraction, cone boundedness, and `isl_tab_ineq_type` classifications. Existing ISL/Polly schedule, dependence, and set/map simplification tests are likely indirect coverage because these APIs are foundational rather than standalone command-line features.
