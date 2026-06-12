# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/nice_region_error/find_anon_type.rs

## Purpose

This file locates the HIR type fragment that corresponds to an anonymous lifetime involved in a nice region diagnostic. It is diagnostic support code: given a `ty::Region` and a generic parameter scope, it maps the compiler's resolved region identity back to the user's function signature so later diagnostics can highlight the specific `&T`, path type, or nested type argument that introduced the elided lifetime.

## Important APIs/data structures

- `find_anon_type(tcx, generic_param_scope, region)` is the public entry point. It returns the matching `hir::Ty` and containing `hir::FnSig`.
- `find_component_for_bound_region` runs the HIR visitor for one parameter type.
- `FindNestedTypeVisitor` tracks `region_def_id` and the current `DebruijnIndex` while walking nested binders.
- `TyPathVisitor` is a second visitor used for `hir::TyKind::Path` to detect lifetimes appearing directly in type arguments.
- The code relies on `tcx.is_suitable_region`, `tcx.named_bound_var`, `ResolvedArg::{EarlyBound,LateBound}`, `visit_ty_unambig`, and `ControlFlow::Break` for early exit.

## Control flow

`find_anon_type` first asks `TyCtxt::is_suitable_region` whether the region can be traced to a local HIR scope and region definition. It fetches the function signature for that scope, then searches each input type. `FindNestedTypeVisitor::visit_ty` handles function pointers and trait objects by shifting the de Bruijn index while entering binders. For reference types, it compares the resolved lifetime's `DefId` and binder depth against the target region. For path types, it first lets the main visitor prefer embedded type arguments, then uses `TyPathVisitor` to find lifetimes immediately attached to the path and returns the whole path type when matched.

## Dependencies

This file depends on HIR traversal (`rustc_hir::intravisit`), bound variable resolution (`rustc_middle::middle::resolve_bound_vars`), and type context APIs (`TyCtxt`, `Region`, `DebruijnIndex`). It does not emit diagnostics itself; it supplies spans and HIR nodes to other nice region error reporters.

## Integration points

The module re-exports `find_anon_type` from `nice_region_error/mod.rs`. `named_anon_conflict.rs` uses it to decide whether an anonymous lifetime should be reported as an explicit-lifetime-required error or suppressed for `self`. Other lifetime diagnostics can use the returned `hir::Ty` and `FnSig` to produce precise labels.

## Risks

The visitor is sensitive to binder depth. Incorrect `shift_in` or `shift_out` behavior around function pointers and trait objects can make it match the wrong lifetime or miss a valid one. Path handling intentionally ignores nested types in `TyPathVisitor`, so changes to HIR representation of generic arguments could affect what gets highlighted. The function only works when `is_suitable_region` can recover a local scope and when the HIR node is a function signature.

## Test/build signals

Useful signals are UI tests for lifetime diagnostics involving elided parameters, nested references like `Vec<&T>`, trait objects, function pointers, and method `self` parameters. Build signals include successful compilation of `rustc_trait_selection` and absence of changed diagnostic spans in compile-fail tests for named versus anonymous lifetime conflicts.
