# Research: sources/llvm-project/polly/lib/External/isl/isl_tab.h

## Purpose

`isl_tab.h` declares ISL's internal tableau data model and the public/private entry points used to build, mutate, query, roll back, and optimize tableaus. It is the contract between the core tableau implementation in `isl_tab.c`, PILP/lexopt code, and basic map/set simplification logic.

The header documents the tableau representation in detail: rows and columns are associated with variables or constraints, the first matrix columns hold denominator and constant terms, an optional big parameter column is used for PILP, column variables form the current sample assignment, and non-negativity of active constraints is preserved by tableau operations.

## Important APIs And Data Structures

- `struct isl_tab_var` stores the tableau position and flags for a variable or constraint: `index`, `is_row`, `is_nonneg`, `is_zero`, `is_redundant`, `marked`, `frozen`, and `negated`.
- `enum isl_tab_undo_type`, `union isl_tab_undo_val`, `struct isl_tab_undo`, and `struct isl_tab_callback` define the rollback protocol. Undo records cover flags, allocations, relax/unrestrict operations, tracked basic-map updates, saved bases, samples, callbacks, and inequality-to-equality conversion.
- `struct isl_tab` is the central state object. It owns the tableau matrix, variable/constraint descriptors, row/column reverse maps, optional row signs, undo stack, tracked `isl_basic_map`, dual vector, sample storage, basis metadata, conflict callback, and state flags.
- `enum isl_tab_row_sign` represents cached row signs used in PILP contexts with a big parameter.
- `enum isl_ineq_type` describes how a candidate inequality relates to a tableau: redundant, separating, cutting, adjacent to an equality, adjacent to an inequality, or error.
- Optimization flags `ISL_OPT_MAX`, `ISL_OPT_FULL`, and `ISL_OPT_QE` configure lexicographic optimization entry points.
- Public construction and update APIs include `isl_tab_from_basic_map`, `isl_tab_from_basic_set`, `isl_tab_from_recession_cone`, `isl_basic_map_update_from_tab`, and `isl_basic_set_update_from_tab`.
- Public query/mutation APIs include `isl_tab_detect_implicit_equalities`, `isl_tab_detect_redundant`, `isl_tab_restore_redundant`, `isl_tab_min`, `isl_tab_add_ineq`, `isl_tab_add_eq`, `isl_tab_add_valid_eq`, `isl_tab_freeze_constraint`, `isl_tab_relax`, `isl_tab_select_facet`, `isl_tab_unrestrict`, and `isl_tab_ineq_type`.
- Private-but-shared declarations expose lower-level primitives such as `isl_tab_dup`, `isl_tab_product`, `isl_tab_pivot`, `isl_tab_add_row`, `isl_tab_kill_col`, div insertion, samples, constants, and undo helpers.

## Control Flow

The header's comments describe the expected lifecycle. A caller creates a tableau from a basic map/set or allocates it directly, adds rows and constraints, then repeatedly queries or mutates it while preserving sample feasibility. Constraint variables are represented as slack variables, so checking a constraint usually means checking the range or sign of the corresponding tableau variable.

Snapshots enable speculative control flow. After `isl_tab_snap`, mutating routines record undo entries. The caller can call `isl_tab_rollback` to restore the prior state or `isl_tab_clear_undo` to invalidate all snapshots and stop tracking undo.

Optimization control flow enters through `isl_tab_min` for scalar LP-style minima or through `isl_tab_basic_map_partial_lexopt` and `isl_tab_basic_map_partial_lexopt_pw_multi_aff` for lexicographic optima. The partial lexopt APIs accept a basic map, optional domain, optional empty-domain result, and flags that select max/full/QE behavior.

## Dependencies

The header depends on `isl_int.h`, `<isl/lp.h>`, `<isl/map.h>`, `<isl/mat.h>`, `<isl/set.h>`, and `isl_config.h`. It uses ISL ownership annotations such as `__isl_give`, `__isl_take`, `__isl_keep`, and `__isl_null`, plus `WARN_UNUSED` annotations to enforce error handling by callers.

The declarations assume ISL's basic map/set/vector/matrix and arbitrary precision integer infrastructure. They also expose some internals, so the header is not a narrow public ABI; it is an internal coordination point for multiple ISL source files.

## Integration Points

`isl_tab.c` implements most declarations in this header. Lexicographic optimization code includes this header to access tableau construction, rollback, scalar LP helpers, and partial lexopt entry points. Other ISL components use the update functions to reflect detected equalities, redundancies, and samples back into `isl_basic_map` and `isl_basic_set`.

The `conflict` callback and `isl_tab_basic_set_non_trivial_lexmin` declarations indicate integration with lexicographic minimum search that can report conflicting constraints. The `isl_tab_lexmin` opaque type provides a higher-level incremental interface for adding equalities, enforcing integrality, and retrieving solutions.

## Risks

The header exposes many fields of `struct isl_tab` directly, so callers can accidentally violate representation invariants. Correct code must keep `mat`, `var`, `con`, `row_var`, `col_var`, row signs, and counters synchronized.

The signed encoding of row/column references is subtle: non-negative entries reference `var`, while negative entries reference `con` via bitwise complement. Misinterpreting this encoding would map constraints to the wrong objects.

The undo stack is extensible but fragile. Adding a new mutating operation without a matching undo type or without preserving ordering can break rollback after speculative optimization.

The big parameter, dead columns, redundant rows, div variables, and samples all add stateful dimensions to the same structure. API users need to honor the documented offsets and the differences between active and inactive rows/columns.

## Test And Build Signals

Build coverage should ensure every declaration matches its implementation and that all `WARN_UNUSED` results are handled by callers. Since this is an internal header, compile failures in unrelated ISL/Polly units are meaningful integration signals.

Runtime tests should cover consumers that use each declared API family: basic map/set simplification, redundancy and equality detection, rollback, lexicographic optimization, non-trivial lexmin, div insertion, and integer sample extraction. Header-level regressions often appear as crashes or invariant failures rather than isolated unit-test failures.
