# Research: sources/rust/compiler/rustc_middle/src/ty/opaque_types.rs

## Purpose

`opaque_types.rs` defines the local opaque type key alias and the reverse-mapping folder used to convert hidden concrete types from a defining function's generic context into the opaque type declaration's generic context.

## Important APIs and Data Structures

- `OpaqueTypeKey<'tcx>` aliases `rustc_type_ir::OpaqueTypeKey<TyCtxt<'tcx>>`.
- `ReverseMapper<'tcx>` stores `tcx`, a generic-argument map, a `do_not_error` guard for closure parent args, and the diagnostic span.
- `ReverseMapper::new` constructs the folder.
- `fold_kind_no_missing_regions_error`, `fold_kind_normally`, and `fold_closure_args` control how generic args are rewritten.
- The `TypeFolder` impl rewrites regions, params, closure/coroutine args, coroutine witnesses, and const params.

## Control Flow

Opaque hidden-type remapping builds a map from function-level generic args to opaque-declaration identity args and then folds the hidden type through `ReverseMapper`. Region folding ignores bound, static, erased, and error regions; early and late params must be present in the map unless `do_not_error` is active, in which case missing closure parent regions become `'static`. Unexpected placeholder or inference regions are compiler bugs.

Type folding special-cases closures, coroutines, and coroutine witnesses by rewriting their args with `fold_closure_args`. Parent generic args of closures are allowed to have missing regions because closure types carry all enclosing lifetimes even if unused; non-parent args are folded normally. Type and const params must map to corresponding type or const args, otherwise diagnostics are emitted and error placeholders are created.

## Dependencies

The file depends on `FxHashMap`, spans and `DefId`, diagnostics such as `ConstNotUsedTraitAlias`, `TyCtxt`, `GenericArg`, `GenericArgKind`, `Ty`, `Const`, `TypeFolder`, and type constructors for closures, coroutines, and coroutine witnesses.

## Integration Points

`ReverseMapper` is used by `ProvisionalHiddenType::remap_generic_params_to_declaration_params` in `ty/mod.rs`. It is part of the implementation for return-position `impl Trait`, type-alias `impl Trait`, and opaque hidden type validation, especially when the hidden type mentions generics from the defining scope.

## Risks

Missing generic arguments must be diagnosed precisely; otherwise opaque types could capture lifetimes, types, or consts not declared in their key. Closure parent lifetime handling is intentionally permissive and relies on those regions being irrelevant after erasure; changing closure generic representation could invalidate the workaround. Unexpected region kinds indicate an earlier compiler phase failed to erase or remap inference state.

## Test and Build Signals

Signals include opaque type tests where hidden types use allowed and disallowed lifetimes, type parameters, and const parameters; diagnostics for non-defining opaque type uses; closures and coroutines inside opaque return types; and MIR borrowck versus HIR typeck remapping behavior. Debug and trace instrumentation should show the reverse map and const checks in failing cases.
