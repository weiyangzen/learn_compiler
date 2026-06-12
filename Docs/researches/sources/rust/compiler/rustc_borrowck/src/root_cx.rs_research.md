# Research: sources/rust/compiler/rustc_borrowck/src/root_cx.rs

## Purpose

`root_cx.rs` orchestrates MIR borrow checking for a root item and all nested bodies. It coordinates collection of region constraints, closure requirement propagation, opaque type hidden-type handling, final region checking, shared hidden-type storage, and propagated results for nested closures/coroutines.

## Important APIs and Data Structures

- `BorrowCheckRootCtxt<'tcx>` stores the root `TyCtxt`, root def-id, hidden opaque types, deferred unconstrained hidden-region errors, collected per-body region constraints, propagated borrowck results, error taint, and optional consumer.
- `do_mir_borrowck()` is the main driver.
- `handle_opaque_type_uses()` runs the opaque clone/compute/deferred/apply/detect pipeline.
- `apply_closure_requirements_modulo_opaques()` resolves the cyclic dependency between nested closure requirements and opaque type handling.
- `apply_closure_requirements()` instantiates and converts closure requirements into constraints for a parent body.
- `finalize()`, `used_mut_upvars()`, and `set_tainted_by_errors()` expose root-level results and state.

## Control Flow

`do_mir_borrowck` iterates nested bodies before the root and stores each `CollectRegionConstraintsResult`. It then applies closure requirements modulo opaques. Bodies independent of opaque types are eagerly fully checked and moved into `propagated_borrowck_results`; bodies depending on opaques remain deferred.

Opaque uses are handled across all deferred bodies together so hidden types are shared at the root level. After opaque processing, remaining deferred bodies receive final closure requirements from nested bodies, are checked with `borrowck_check_region_constraints`, and their results are stored for parents or final access.

The modulo-opaques phase computes provisional closure requirements for nested bodies that themselves depend on opaques, allowing parent bodies to compute defining uses before the final opaque equality constraints are applied.

## Dependencies

This file depends on opaque-type region inference helpers, `borrowck_collect_region_constraints`, `borrowck_check_region_constraints`, `compute_closure_requirements_modulo_opaques`, `constraint_conversion::ConstraintConversion`, MIR `ConstraintCategory`, `Locations`, `ClosureRegionRequirements`, `CollectRegionConstraintsResult`, and `PropagatedBorrowCheckResults`.

## Integration Points

It is the shared context used by the borrowck entry point for a root and its nested items. It connects nested body traversal, region constraint collection, closure requirement propagation, opaque type hidden-type computation, consumer APIs, and final hidden-type arena allocation.

## Risks

Ordering is critical: nested bodies must be available before parents, opaque hidden types must be computed across bodies, and closure requirements must be applied both modulo opaques and finally. Removing eager completion for non-opaque bodies would be mostly performance-related, but misclassifying opaque dependence can miss requirements. Deferred opaque errors are suppressed until region errors are known, so error sequencing affects diagnostics.

## Test and Build Signals

Signals include correct borrowck for nested closures/coroutines, used mutable upvar propagation, RPIT/TAIT hidden types shared across nested bodies, bodies with and without opaque dependencies, and no ICEs when finalizing after earlier errors. Build signals include successful type checking of the per-body `FxIndexMap` traversal assumptions.
