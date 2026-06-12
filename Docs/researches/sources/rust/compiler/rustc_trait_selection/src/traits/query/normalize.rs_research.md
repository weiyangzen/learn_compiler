# Research: sources/rust/compiler/rustc_trait_selection/src/traits/query/normalize.rs

## Purpose

`query/normalize.rs` implements query-based deep normalization for values in an inference context. It folds through types, consts, and predicates, invokes canonical tcx normalization queries for aliases, and returns normalized values plus obligations. In next-solver mode, it delegates to local deep normalization instead.

## Important APIs/Data Structures

- `QueryNormalizeExt<'tcx>` extends `At<'a, 'tcx>` with `query_normalize`.
- `NormalizationResult` is re-exported from `rustc_middle::traits::query`.
- `MaxEscapingBoundVarVisitor` counts skipped universes needed when normalizing values with escaping bound variables.
- `QueryNormalizer<'a, 'tcx>` is the fallible folder that performs old-solver normalization.
- `QueryNormalizer` fields track the inference context, cause, parameter environment, generated obligations, a small cache, opaque recursion depth, and bound-var universes.

## Control Flow

`query_normalize` first computes placeholder universe slots if the input contains escaping bound variables. Under the next solver, it calls `deeply_normalize_with_skipped_universes` and returns a value with no explicit obligations on success. Under the old solver, it skips work when `needs_normalization` is false; otherwise it constructs `QueryNormalizer` and folds the value.

`QueryNormalizer::try_fold_ty` caches normalized types, handles opaque aliases differently by typing mode, and normalizes projection, inherent, and free aliases by converting them to alias terms. In post-analysis mode, opaque aliases are expanded through `type_of(def_id)` with recursion-depth checks.

`try_fold_const` normalizes unevaluated consts. Anonymous consts are evaluated with escaping bound vars replaced, while other unevaluated consts are routed through alias-term normalization.

`try_fold_free_or_assoc` replaces escaping bound variables with placeholders when needed, folds alias args, canonicalizes `param_env.and(term)`, calls the correct tcx normalization query for projection, free alias, or inherent projection, instantiates the query response and region obligations, replaces placeholders back, records obligations, and continues folding if normalization exposed further const projections or free aliases.

## Dependencies

- Uses `At`, `InferCtxt`, `OriginalQueryValues`, and query-response instantiation APIs from the local inference layer.
- Uses `needs_normalization` from `crate::traits::normalize`.
- Uses `BoundVarReplacer` and `PlaceholderReplacer` for higher-ranked normalization.
- Uses tcx queries `normalize_canonicalized_projection`, `normalize_canonicalized_free_alias`, and `normalize_canonicalized_inherent_projection`.
- Uses `deeply_normalize_with_skipped_universes` for the next solver.
- Uses error reporting through `InferCtxtErrorExt` and `OverflowCause` for recursive opaque normalization.

## Integration Points

- Dropck uses `query_normalize` to normalize dtorck types before expanding them.
- Type-op normalization in `traits/query/type_op/normalize.rs` builds on related tcx type-op queries but is separate from this folder-style normalizer.
- Codegen and post-analysis paths use this style of normalization when lifetimes can be ignored or opaque aliases can be revealed.
- Rustdoc is specially tolerated for unexpected ambiguity because it may normalize not-well-formed types.

## Risks

- Escaping-bound-var handling is intentionally lazy and depends on maintaining the universe stack correctly through binders.
- Old-solver normalization assumes projection queries are unambiguous for well-formed inputs; ambiguity outside rustdoc is reported as a delayed bug.
- Opaque expansion is typing-mode-sensitive. Revealing opaque hidden types too early can perturb inference and type checking.
- The type cache is keyed only by `Ty<'tcx>` within one normalization run; incorrect reuse across different environments would be unsound, but the cache is local.
- Recursive opaque aliases can overflow or become self-recursive, requiring careful error-term recovery.

## Test/Build Signals

- Normalization tests for associated types, inherent associated types, free aliases, anonymous consts, and nested const projections exercise this file.
- Opaque type reveal tests across analysis, borrowck, and post-analysis modes are important signals.
- Rustdoc normalization of incomplete or not-well-formed types exercises the ambiguity tolerance.
- Delayed bugs for unexpected ambiguity or recursive opaque types indicate normalization invariant violations.
