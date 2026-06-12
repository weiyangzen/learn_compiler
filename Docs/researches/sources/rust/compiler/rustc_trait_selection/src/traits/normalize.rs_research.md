# Research: sources/rust/compiler/rustc_trait_selection/src/traits/normalize.rs

## Purpose

This file implements deep normalization for the old trait solver. It folds types, constants, predicates, and aliases, resolving associated type/const projections, inherent projections, free aliases, opaque types in post-analysis, and evaluatable anonymous constants while collecting obligations required by normalization.

## Important APIs/data structures

- `NormalizeExt` extends `At<'_, 'tcx>` with `normalize` and `deeply_normalize`.
- `normalize_with_depth` and `normalize_with_depth_to` run old-solver normalization with explicit recursion depth and obligation accumulation.
- `needs_normalization` checks whether a value contains aliases relevant for the current typing mode.
- `AssocTypeNormalizer` is the main `TypeFolder`. It tracks `SelectionContext`, parameter environment, cause, output obligations, recursion depth, and placeholder universes.
- Normalization methods handle trait projections, inherent projections, free aliases, opaque aliases, and unevaluated const aliases.

## Control flow

`NormalizeExt::normalize` delegates to the next solver when active; otherwise it skips the `Unnormalized` wrapper, creates a `SelectionContext`, and folds with `AssocTypeNormalizer`. `deeply_normalize` similarly delegates in next-solver mode, while old-solver mode requires an empty fulfillment context, registers normalization obligations into it, evaluates them with ambiguity as errors, resolves variables, and clears leftovers on error.

`AssocTypeNormalizer::fold` resolves inference variables, asserts no escaping bound vars at top level, and skips folding if no relevant aliases exist. Trait and inherent projection normalization first handles escaping bound variables by replacing them with placeholders, normalizing, then replacing placeholders back. Without escaping vars, it recursively folds args and calls projection normalization helpers directly. Free aliases add predicates from the alias definition as obligations, update the cause to indicate the type alias, check recursion depth, and fold the alias body.

`fold_ty` treats opaque types as rigid until `TypingMode::PostAnalysis`; in post-analysis it reveals the concrete type and folds recursively. Projection, inherent, and free aliases dispatch to their specialized normalizers. `fold_const` mostly skips when `generic_const_exprs` is enabled, except type consts; it normalizes associated consts, inherent consts, free const aliases, and anonymous constants by evaluating them with escaping bound vars temporarily replaced.

## Dependencies

The file depends on old `SelectionContext`, projection helpers, bound-var and placeholder replacement utilities, `InferCtxt` normalization traits, recursion-limit diagnostics, next-solver normalization for delegation, and const evaluation from the trait root.

## Integration points

`engine.rs`, `fulfill.rs`, `effects.rs`, `misc.rs`, and `mod.rs` use normalization through `NormalizeExt`, `normalize_with_depth_to`, or `ObligationCtxt::normalize`. The file is old-solver specific but forwards to next-solver normalization through `crate::solve` when required.

## Risks

Binder handling around escaping bound variables is subtle; registering obligations that contain escaping vars would be invalid, so placeholder replacement must be exact. Opaque reveal behavior changes by typing mode and can affect soundness. Free alias normalization adds obligations and recurses, so recursion-limit diagnostics and cause spans matter. Const normalization is feature-gated and contains special cases for type consts and anonymous constants.

## Test/build signals

Signals include associated type normalization tests, inherent associated type/const tests, lazy type alias tests, opaque type reveal/codegen tests, generic const normalization, higher-ranked projection tests, recursion-limit diagnostics, and old/new solver normalization comparisons.
