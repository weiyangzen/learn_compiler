# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/mod.rs

## Purpose

This file defines the top-level error reporting context for `rustc_trait_selection`. It exposes the `infer` and `traits` diagnostic modules and provides `TypeErrCtxt`, a helper wrapper around `InferCtxt` used when constructing and emitting type and trait inference diagnostics.

## Important APIs/data structures

- `pub mod infer` and `pub mod traits` expose the two diagnostic subtrees.
- `TypeErrCtxt<'a, 'tcx>` stores an `InferCtxt`, optional in-progress `TypeckResults`, diverging fallback state, and two callback fields.
- `normalize_fn_sig` normalizes or skips normalization for function signatures depending on context.
- `autoderef_steps` supplies autoderef information during type checking.
- The `InferCtxtErrorExt` extension trait adds `InferCtxt::err_ctxt`.
- `TypeErrCtxt::dcx` returns the diagnostic context handle.
- `Deref<Target = InferCtxt>` lets diagnostic code call inference context methods directly.

## Control flow

Calling `InferCtxt::err_ctxt` constructs a `TypeErrCtxt` for non-typeck contexts. It leaves `typeck_results` absent, disables diverging fallback state, sets function signature handling to skip normalization, and installs an autoderef callback that debug-asserts because autoderef data should not be used outside typeck. `TypeErrCtxt::dcx` forwards to the underlying inference context. The deprecated `TypeErrCtxt::err_ctxt` method deliberately bugs if called, preventing accidental loss of richer `TypeErrCtxt` state.

## Dependencies

The file depends on `rustc_infer::infer::InferCtxt`, predicate obligations, diagnostic context handles, and core type structures such as `Ty`, `PolyFnSig`, and `Unnormalized`. It uses `rustc_macros::extension` to define the extension trait.

## Integration points

Every file in the listed subset extends or consumes `TypeErrCtxt`. Region diagnostics, type mismatch notes, and suggestion helpers all rely on its access to `InferCtxt`, type checking results, normalization behavior, and diagnostic context. Type checking code can construct a richer `TypeErrCtxt` directly, while non-typeck inference uses the extension method here.

## Risks

The wrapper should only be created when diagnostics will actually be emitted, because it exposes expensive diagnostic utilities. Accidentally using `InferCtxt::err_ctxt` from a place that already has typeck-specific state would drop `typeck_results`; the deprecated panic method guards against that. The default `autoderef_steps` callback is intentionally unusable outside typeck, so suggestion code must check that the context provides the richer callback before relying on autoderef behavior.

## Test/build signals

Build signals are module visibility, extension trait expansion, and successful deref-based method calls from diagnostic modules. Runtime test signals are diagnostics emitted both from typeck-rich contexts and general inference contexts without panics from missing typeck results or unsupported autoderef callbacks.
