# Research: sources/rust-clippy/clippy_lints/src/unconditional_recursion.rs

## Purpose
Defines `UNCONDITIONAL_RECURSION`, detecting trait method implementations that cannot return without recursively calling themselves.

## Important APIs/Data Structures
`UnconditionalRecursion` stores `default_impl_for_type`; helpers include `check_partial_eq`, `check_to_string`, `check_from`, `CheckCalls`, `get_impl_trait_def_id`, and return-analysis utilities.

## Control Flow
The pass analyzes selected trait methods, skips derived impls, inspects return sites and call expressions, and emits a diagnostic when a recursive call is the unconditional path. It has specialized handling for `PartialEq`, `ToString`, `Default`, and conversion traits.

## Dependencies
Uses rustc HIR visitors, typeck results, trait/assoc resolution, `ReturnsVisitor`, `FxHashMap`, and Clippy helper APIs for function def IDs and expressions.

## Integration Points
Registered as a `LateLintPass`; it hooks method/function bodies and stores cross-method state for default implementations.

## Risks
Recursion analysis is pattern-based, so complex control flow or trait dispatch can evade it. Overly broad matching could flag valid delegations, hence many trait-specific guards.

## Test/Build Signals
UI tests should cover recursive `PartialEq::eq/ne`, `ToString::to_string`, `Default::default`, `From`/conversion implementations, conditional returns, derived impls, and non-recursive delegation.
