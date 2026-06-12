# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/outlives/obligations.rs

## Purpose
This file implements registration of outlives constraints and assumptions in the next-solver inference context. It translates generic argument outlives predicates into region constraints or delayed type-outlives obligations.

## Important APIs and Data Structures
- `InferCtxt::register_outlives_constraint` dispatches `ArgOutlivesPredicate` by argument kind.
- `register_region_outlives_constraint` registers region-to-region subtyping constraints.
- `register_type_outlives_constraint_inner` pushes a delayed `TypeOutlivesConstraint` with undo logging.
- `register_type_outlives_constraint` filters global types and records nontrivial type-outlives requirements.
- `register_region_assumption` records assumed outlives predicates with undo logging.

## Control Flow
For lifetime arguments, `'a: 'b` becomes a subregion constraint `'b <= 'a`. For type arguments, `T: 'r` is skipped if the type is global; otherwise it is pushed to `region_obligations`. Const arguments are unreachable for outlives registration. Region assumptions are appended separately so later region checking can treat them as assumed bounds.

## Dependencies
The file depends on `rustc_type_ir::OutlivesPredicate`, `TypeVisitableExt`, undo logging, local `ArgOutlivesPredicate`, `RegionOutlivesPredicate`, `GenericArgKind`, `Ty`, `Region`, `TypeOutlivesConstraint`, and inference snapshot `UndoLog`.

## Integration Points
Canonical query response instantiation registers returned outlives constraints through these methods. Region solving/checking later consumes `region_obligations` and `region_assumptions` from `InferCtxtInner`.

## Risks
Global-type filtering must match the intended definition of types that cannot carry interesting lifetime obligations. Const outlives is marked unreachable, so any future const-lifetime relation support must update this dispatch. Every push must remain undo-logged to preserve snapshot rollback correctness.

## Test and Build Signals
Signals include region subtyping from lifetime outlives predicates, delayed type-outlives obligations, snapshot rollback after registering constraints, and canonical query responses that include outlives assumptions.
