# Research: sources/rust/compiler/rustc_hir_typeck/src/expectation.rs

## Purpose

`expectation.rs` defines the downward type-hint model used while checking expressions. An `Expectation` represents what type information the surrounding context can safely propagate into an expression before the expression's own type is fully known.

The file distinguishes hard expected types from weaker hints such as cast targets and rvalue hints for unsized coercions.

## Important APIs/Data Structures

- `Expectation::NoExpectation` means no useful expected type is available.
- `Expectation::ExpectHasType(Ty<'tcx>)` means the expression should have that type or a subtype and can become a hard constraint.
- `Expectation::ExpectCastableToType(Ty<'tcx>)` means the expression will later be cast to that type, but the target should not always constrain branch inference.
- `Expectation::ExpectRvalueLikeUnsized(Ty<'tcx>)` is a hint for rvalues that will be wrapped in `&` or `Box` and then coerced to an unsized target such as a slice or trait object.
- `try_structurally_resolve_and_adjust_for_branches` weakens expectations before checking branch-like constructs.
- `rvalue_hint` creates either `ExpectRvalueLikeUnsized` or `ExpectHasType` by inspecting the structural tail of the expected type.
- `to_option`, `only_has_type`, and `coercion_target_type` convert expectations into optional concrete types or fresh coercion target variables.

## Control Flow

Branch adjustment keeps `ExpectHasType` only when the resolved expected type is not a bare type variable. It preserves `ExpectRvalueLikeUnsized` but drops castable and absent expectations. This avoids prematurely constraining one branch of an `if` or match based on a loose cast target or unconstrained inference variable.

`rvalue_hint` builds an obligation cause span from the ADT definition or current body, inspects the raw structural tail of the type, and returns `ExpectRvalueLikeUnsized` for slices, `str`, and trait objects. All other types become `ExpectHasType`.

`resolve` performs a shallow best-effort resolution of contained types. `to_option` exposes any non-empty expectation as a type hint, while `only_has_type` only returns the hard `ExpectHasType` constraint. `coercion_target_type` returns that hard type or creates a fresh type variable for coercion contexts that need a target.

## Dependencies

The file depends on `rustc_middle::ty` for `Ty` and type-kind inspection, `rustc_middle::traits::ObligationCause` for structural tail analysis, `rustc_span::Span`, and local `FnCtxt` services such as resolving inference variables, allocating fresh type variables, and accessing `TyCtxt`.

It imports the enum variants with `use super::Expectation::*`, keeping method bodies concise.

## Integration Points

Expression checking passes `Expectation` values down into subexpressions. Closure checking consumes `Expectation::to_option` to infer closure signatures from context. Coercion setup uses `coercion_target_type` when a hard expected type is absent.

Rvalue hints are important for expressions like `&[1, 2, 3]` expected as `&[isize]`: the inner array expression should receive an element-type hint without being forced to have the unsized slice type directly.

## Risks

Over-propagating `ExpectCastableToType` or unresolved type variables into branches can cause premature and incorrect inference. Under-propagating expectations can reduce diagnostics and literal type inference quality.

`rvalue_hint` contains a FIXME noting a missing normalization call. Types whose structural tail requires normalization may not receive the ideal rvalue-like-unsized hint.

The distinction between hard constraints and hints is subtle. Treating `ExpectRvalueLikeUnsized` as a hard type would reject valid sized rvalues that later unsize through a wrapper.

## Test/Build Signals

Relevant tests include branch inference with casts, unconstrained expected variables in `if`/match arms, unsized rvalue coercion such as `&[array]` to slice references, trait-object rvalue hints, closure expectation propagation, and coercion target inference when no hard expected type exists.

Build signals should include diagnostics and type inference around integer literals, arrays, `Box`/reference unsizing, and branch LUB behavior.
