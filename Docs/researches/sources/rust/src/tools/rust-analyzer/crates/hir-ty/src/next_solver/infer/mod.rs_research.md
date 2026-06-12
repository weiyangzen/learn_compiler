# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/mod.rs

## Purpose
This is the main inference-context module for the next trait solver. It defines inference state, builder APIs, variable creation/resolution, obligation evaluation helpers, region and opaque bookkeeping, binder instantiation, and diagnostic trace data.

## Important APIs and Data Structures
- `InferCtxtInner` contains undo-logged mutable state: type variables, const/int/float unification tables, region constraints, region obligations/assumptions, and opaque type storage.
- `InferCtxt` stores the interner, typing mode, mutable inner state, taint flag, current universe, and optional obligation inspector.
- `InferOk` and `InferResult` pair operation results with generated obligations.
- `ValuePairs`, `TypeTrace`, and `BoundRegionConversionTime` support diagnostics and binder instantiation.
- `InferCtxtBuilder` and `DbInternerInferExt` create inference contexts, including canonical inputs.
- `TyOrConstInferVar` supports efficient stalled-goal invalidation checks.
- `MemberConstraint` records region membership constraints for opaque type diagnostics.

## Control Flow
`InferCtxtBuilder::build` initializes all inference tables and requires an interner with a crate. Predicate evaluation runs in a probe, registers the obligation in an `ObligationCtxt`, evaluates obligations, and translates errors, region constraints, or opaque additions into `EvaluationResult`. Variable creation routes through universe-aware helpers. Resolution first performs shallow probes of type/const/int/float tables, while `resolve_vars_if_possible` folds a value opportunistically without changing inference state. Binder instantiation builds fresh generic args for bound vars and uses bound-var replacement. Opaque and region helpers mutate undo-logged storage.

## Dependencies
The module depends on `ena` unification tables, `rustc_type_ir` inference ids and folding traits, `rustc_next_trait_solver` evaluation types, local modules for canonicalization, relation, selection, snapshots, traits, region constraints, opaque types, and next-solver core types.

## Integration Points
Almost every next-solver inference path flows through this module. It is used by fulfillment, canonicalization, relation/lattice operations, selection checks, opaque type handling, and diagnostic inspection.

## Risks
`RefCell` borrow patterns are hot and can panic if nested mutable borrows are introduced. Snapshot undo logging must cover every mutation to maintain probe rollback correctness. Several APIs intentionally approximate rustc behavior, including coercion fallback, opaque-type checks, and region handling. The `InferOk` must-use contract is important; dropping obligations can silently miss required predicates.

## Test and Build Signals
Signals include inference variable creation/resolution, snapshot rollback, obligation evaluation classifications, type/const equality, region constraints, opaque type snapshots, binder instantiation, copy/sized helper queries, and diagnostics after tainted errors.
