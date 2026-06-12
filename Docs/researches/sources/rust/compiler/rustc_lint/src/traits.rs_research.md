# Research: sources/rust/compiler/rustc_lint/src/traits.rs

## Purpose

This file implements lints for misleading uses of `Drop`: `drop_bounds` warns about generic bounds of the form `T: Drop`, and `dyn_drop` warns about trait objects such as `dyn Drop`.

## Important APIs and Data Structures

`DropTraitConstraints` is a late lint pass declared for both lints. `check_item` inspects explicit predicates of HIR items and looks for trait predicates whose trait is the `Drop` lang item. `check_ty` inspects `hir::TyKind::TraitObject` bounds and looks for `Drop`.

Diagnostics use `DropTraitConstraintsDiag` and `DropGlue` from `lints.rs`; both mention the `needs_drop` diagnostic item as the recommended conceptual alternative.

## Control Flow

For item predicates, `check_item` iterates `tcx.explicit_predicates_of(item.owner_id)`, filters to trait clauses, checks whether the trait is `Drop`, skips opaque self types to allow `impl Drop` drop-guard patterns, resolves the `needs_drop` diagnostic item, and emits `DROP_BOUNDS`.

For type nodes, `check_ty` filters to trait object types, checks each bound's trait def id against the `Drop` lang item, resolves `needs_drop`, and emits `DYN_DROP` on the bound span.

## Dependencies

The implementation depends on HIR items and types, explicit predicate queries, `ClauseKind::Trait`, lang item lookup for `Drop`, diagnostic item lookup for `needs_drop`, and type helpers such as `self_ty().is_opaque()`.

## Integration Points

The pass runs late because explicit predicates and trait-object bounds need type context. It integrates with diagnostics that explain why `Drop` does not indicate whether a value has drop glue and why `std::mem::needs_drop` is usually the right operation.

## Risks

The lint is intentionally heuristic: there may be obscure code that deliberately bounds on `Drop`, so it remains warn-level. The `impl Drop` opaque exception is important; removing it could warn on accepted drop-guard idioms. If `needs_drop` diagnostic item lookup fails, the pass returns without emitting.

## Test and Build Signals

Tests should cover `fn f<T: Drop>()`, where-clause drop bounds, trait object `dyn Drop`, opaque `impl Drop` exceptions, and missing or renamed diagnostic item behavior. Build signals include changes to predicate representation, trait-object HIR, and lang item APIs.
