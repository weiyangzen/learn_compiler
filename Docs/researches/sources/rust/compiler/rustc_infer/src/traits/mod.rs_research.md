# Research: sources/rust/compiler/rustc_infer/src/traits/mod.rs

## Purpose
This module defines and re-exports core trait-resolution data types used by inference. It provides the generic `Obligation` wrapper and aliases for predicate, trait, and poly-trait obligations.

## Important APIs/Data Structures
`Obligation<T>` stores the cause, parameter environment, predicate, and recursion depth for a proof obligation. Type aliases include `PredicateObligation`, `TraitObligation`, `PolyTraitObligation`, `PredicateObligations`, and `Selection`. The module re-exports `TraitEngine`, `ScrubbedTraitError`, projection cache types, and most of `rustc_middle::traits`.

## Control Flow
`Obligation::new`, `with_depth`, `misc`, and `with` construct obligations while upcasting predicates. `set_depth_from_parent` tracks nested proof depth. Equality and hashing intentionally ignore cause and recursion depth for performance. `PredicateObligation::flip_polarity` flips positive/negative predicates, and `PolyTraitObligation` exposes derived causes, polarity, and self type helpers.

## Dependencies
The module depends on HIR IDs, `rustc_middle::traits` and `ty`, `Certainty`, `NoSolution`, spans, `ThinVec`, and the local `engine`, `project`, `structural_impls`, and `util` modules.

## Integration Points
Inference relations return `PredicateObligations`; trait engines consume them; diagnostics inspect causes and recursion depth. Projection normalization types are re-exported from here for callers that do not need to know the private `project` module path.

## Risks
Ignoring cause/depth in equality and hashing is performance-sensitive but can surprise code expecting full structural identity. Recursion depth must be maintained by evaluators to avoid nontermination. Re-export changes ripple broadly across compiler crates.

## Test/Build Signals
Signals include trait selection and fulfillment tests, negative impl polarity tests, recursion-limit tests, and compile-time size assertion for `PredicateObligation` on 64-bit targets.
