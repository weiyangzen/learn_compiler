# Research: sources/rust/compiler/rustc_middle/src/traits/solve.rs

## Purpose

`traits/solve.rs` adapts the generic `rustc_type_ir::solve` API to rustc_middle's `TyCtxt` interner. It re-exports solver vocabulary and defines the interned external-constraints wrapper used by the new trait solver.

## Important APIs/Data Structures

Type aliases include `Goal`, `QueryInput`, `QueryResult`, `CandidateSource`, `CanonicalInput`, `CanonicalResponse`, `FetchEligibleAssocItemResponse`, and `PredefinedOpaques`. `ExternalConstraints<'tcx>` wraps interned `ExternalConstraintsData<TyCtxt<'tcx>>`, dereferences to that data, and implements `TypeFoldable` and `TypeVisitable`.

## Control Flow

Most solver behavior lives in `rustc_type_ir`. This file's active control flow is folding and visiting external constraints. Folding returns the original value for empty constraints as a performance shortcut; otherwise it folds/clones region constraints, opaque types, and normalization nested goals, then interns the rebuilt data through the folder's `TyCtxt`. Visiting walks those same fields.

## Dependencies

The module depends on `rustc_type_ir::solve`, interned allocation, stable hashing, type folding/visiting traits, `TyCtxt`, `Ty`, opaque type keys, and the `try_visit!` helper.

## Integration Points

The new solver uses these aliases as rustc_middle-facing query and response types. External constraints carry region constraints, opaque type definitions, and normalization nested goals out of solver responses into inference and fulfillment contexts.

## Risks

Folding currently clones region constraints and normalization goals, so non-empty constraints may be performance-sensitive. Any missed field in folding or visiting would make solver responses fail to respect substitutions or leak unvisited type content. The empty fast path must stay consistent with `ExternalConstraintsData::is_empty`.

## Test/Build Signals

Build signals are compatibility with `rustc_type_ir` solver traits and successful creation of `mk_external_constraints`. Test signals include new-solver tests involving opaque types, region constraints, nested normalization goals, canonical responses, folding through substitutions, and empty-response performance paths.
