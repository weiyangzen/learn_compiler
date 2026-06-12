# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/normalize.rs

## Purpose
This file implements deep alias normalization for the next trait solver. It walks an already-resolved type-foldable value, replaces aliases and unevaluated consts with inference variables, emits `AliasRelate(..., Equate)` obligations, drives fulfillment, and returns the normalized value or solver errors.

## Important APIs/Data Structures
- `deeply_normalize`, `deeply_normalize_with_skipped_universes`, and `deeply_normalize_with_skipped_universes_and_ambiguous_coroutine_goals` are the public normalization entry points.
- `NormalizationFolder` owns the `At` context, a `FulfillmentCtxt`, recursion depth, skipped binder universes, and stalled coroutine goals.
- `deeply_normalize_for_diagnostics` is a best-effort diagnostic helper that preserves the original subterm when normalization fails.

## Control Flow
The main entry creates a fulfillment context and a `NormalizationFolder`, folds the input, evaluates all remaining obligations with ambiguity as an error, and returns any stalled coroutine goals separately. When the folder sees an alias type or unevaluated const, it creates a fresh inference term, registers an alias-equate obligation, evaluates obligations, drains coroutine-stalled obligations, resolves the inference term, and recursively folds the result.

## Dependencies
It depends on `rustc_next_trait_solver::placeholder::BoundVarReplacer`, `rustc_type_ir` folding/flag traits, next-solver `FulfillmentCtxt`, `InferCtxt`, `At`, `Obligation`, `PredicateKind`, and `PlaceholderReplacer`.

## Integration Points
The code is called through `At`/`ObligationCtxt` normalization helpers and is a bridge between rust-analyzer inference state and rustc-style alias obligations. Placeholder replacement lets it normalize aliases containing escaping bound variables without losing binder structure.

## Risks
Normalization assumes inputs have no unresolved inference other than those it creates; debug assertions catch shallow unresolved values but release builds may continue. Recursion-limit handling returns overflow errors through an obligation without diagnostic emission. Universe bookkeeping is delicate for skipped binders and placeholder restoration.

## Test/Build Signals
No direct tests live in this file. Coverage is indirect through hir-ty inference, opaque type, associated type, coroutine, and diagnostic tests that require normalized aliases to display and solve correctly.
