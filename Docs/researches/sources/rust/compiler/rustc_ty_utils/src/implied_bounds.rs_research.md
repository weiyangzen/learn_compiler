# Research: sources/rust/compiler/rustc_ty_utils/src/implied_bounds.rs

## Purpose

`implied_bounds.rs` provides the `assumed_wf_types` query for `rustc_ty_utils`. It computes the types whose well-formedness may be assumed while checking an item, especially function signatures, impl headers, associated items, and RPITIT synthetic associated types.

## Important APIs and Data Structures

- `provide` installs `assumed_wf_types` and `assumed_wf_types_for_rpitit`.
- `assumed_wf_types` returns an arena-backed slice of `(Ty<'tcx>, Span)` pairs.
- `fn_sig_spans` aligns function input/output types with HIR spans.
- `impl_spans` aligns impl self type and trait arguments with spans, including fallback spans for defaulted trait args.
- The RPITIT path uses `ImplTraitInTraitData`, `FxHashMap`, `fold_regions`, `GenericArgs::rebase_onto`, and `EarlyBinder::iter_instantiated_copied`.

## Control Flow

The query dispatches on `DefKind`. Free functions collect liberated input and output types from the function signature. Associated functions inherit the parent impl or trait assumptions, then append their own signature types. Impls collect either the self type alone or trait-ref argument types plus self type. RPITIT associated types have special handling: trait-side RPITITs remap liberated late-bound regions back to early-bound opaque parameters, while impl-side RPITITs instantiate the trait RPITIT assumptions through the impl trait ref and chain the impl assumptions.

Items without relevant assumptions return an empty list, and unsupported def kinds are treated as internal errors with `span_bug`.

## Dependencies

This file depends on HIR def kinds and nodes, `TyCtxt` queries such as `fn_sig`, `impl_trait_ref`, `assumed_wf_types`, `generics_of`, and `opt_rpitit_info`, plus region folding utilities from `rustc_middle::ty`.

## Integration Points

The query feeds type-checking and well-formedness checks that need signature-derived assumptions. It is consumed indirectly through `TyCtxt::assumed_wf_types` and by the RPITIT-specific `assumed_wf_types_for_rpitit` provider installed here.

## Risks

Span/type alignment relies on `zip_eq` and `unwrap`, so HIR/signature shape mismatches become compiler bugs. RPITIT lifetime remapping is subtle because late-bound regions from a function signature are represented differently from early-bound opaque generics. Impl-side rebasing must preserve the exact trait-to-impl generic argument relationship or assumptions can be unsound.

## Test and Build Signals

Relevant signals include successful compiler builds, RPITIT tests involving captured lifetimes, associated functions inheriting impl bounds, impls with defaulted trait arguments, and diagnostics pointing at the expected function or impl spans when implied well-formedness assumptions fail.
