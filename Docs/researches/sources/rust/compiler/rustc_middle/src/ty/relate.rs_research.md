# Research: sources/rust/compiler/rustc_middle/src/ty/relate.rs

## Purpose

This file implements `rustc_type_ir::relate::Relate` for key `TyCtxt`-specific middle-layer types. Relating is the generic operation used by subtyping, equality, variance, and other type relations to walk two type-system values in parallel while delegating type, region, const, and argument-specific decisions to a `TypeRelation`.

The file is intentionally small because most relation machinery is reexported from `rustc_type_ir::relate`; it provides the rustc_middle-specific dispatch and reconstruction logic.

## Important APIs and Data Structures

- `pub use rustc_type_ir::relate::*` reexports the generic relation traits and helpers.
- `RelateResult<'tcx, T>` aliases the generic result type specialized to `TyCtxt<'tcx>`.
- `Relate` impls are provided for `Ty<'tcx>`, `ty::Pattern<'tcx>`, dyn existential predicate lists, `ty::GenericArgsRef<'tcx>`, `ty::Region<'tcx>`, `ty::Const<'tcx>`, `ty::Expr<'tcx>`, `ty::GenericArg<'tcx>`, and `ty::Term<'tcx>`.
- Errors use `TypeError`, including `Mismatch` and `ExistentialMismatch(ExpectedFound::new(a, b))`.

## Control Flow

For core atomic handles, relation delegates directly to the active relation: `Ty` calls `relation.tys`, `Region` calls `relation.regions`, and `Const` calls `relation.consts`.

`Pattern` relation matches pattern kind pairs. Range patterns relate their start and end constants/pattern values and reconstruct through `tcx.mk_pat`; `NotNull` only relates with `NotNull`; `Or` patterns require equal lengths, relate each arm pairwise, and intern the resulting list with `mk_patterns_from_iter`. Any mismatched pattern shape returns `TypeError::Mismatch`.

Dyn existential predicate lists first check equal length as a fast mismatch path. They then zip predicates and require matching variants: trait predicates relate as rebound trait predicates, projection predicates relate as rebound projection predicates, and auto traits must have identical `DefId`s. Successful pairs are collected through `tcx.mk_poly_existential_predicates_from_iter`; mismatches return `ExistentialMismatch`.

`GenericArgsRef` delegates to `relate_args_invariantly`, enforcing invariant relation over generic argument lists. `Expr` relation first requires identical expression operator shape for binops, unary ops, calls, and casts, then relates the expression args and reconstructs with `ty::Expr::new`. `GenericArg` dispatches by lifetime/type/const kind and wraps the related result back into a generic arg; cross-kind generic args are treated as an impossible internal case. `Term` relates only type-with-type or const-with-const pairs.

## Dependencies

The file depends on `rustc_type_ir::relate` for the generic traits, `crate::ty::error::{ExpectedFound, TypeError}` for relation errors, and `TyCtxt` interning methods for reconstructed patterns and existential predicate lists. It also uses standard iterator zipping for parallel traversal.

## Integration Points

These impls are used by inference, trait solving, subtyping/equality, variance-sensitive relation code, dyn trait object relation, const-generic expression relation, and any generic algorithm that calls `relation.relate(a, b)` on rustc_middle values. The invariant generic-args implementation is especially important because many higher-level relations depend on it as the default relation for type/const/lifetime args unless a specialized variance-aware path is chosen elsewhere.

## Risks

Shape checks must stay synchronized with enum variants. Adding a new `PatternKind`, `ExprKind`, `GenericArgKind`, `TermKind`, or existential predicate variant requires updating this file or build exhaustiveness will fail. The dyn existential relation assumes canonical ordering and matching list lengths; if object predicate normalization changes, relation behavior may become too strict or produce less helpful mismatch errors. The generic-arg cross-kind branch is a `bug!`, so callers must only relate args from positions with the same generic parameter kind.

## Test and Build Signals

Compile-time exhaustiveness is a strong signal for new variants. Behavioral coverage comes from type inference, subtyping, object type equality/subtyping, const generic expression matching, pattern type checking, and trait solver tests. UI tests involving dyn trait mismatch diagnostics or const-generic expression mismatches can expose error classification changes.
