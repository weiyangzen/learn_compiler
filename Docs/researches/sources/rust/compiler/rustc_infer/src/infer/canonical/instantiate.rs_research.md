# Research: sources/rust/compiler/rustc_infer/src/infer/canonical/instantiate.rs

## Purpose

This file instantiates canonical values by replacing canonical bound variables with concrete `CanonicalVarValues`.

## Important APIs/Data Structures

`CanonicalExt` is an extension trait for `Canonical<'tcx, V>` with `instantiate` and `instantiate_projected`. `instantiate_value` applies a set of canonical variable values to any foldable value. `CanonicalInstantiator` is the `TypeFolder` that performs replacement and caches folded types.

## Control Flow

`instantiate` delegates to `instantiate_projected` with a clone projection. `instantiate_projected` checks that the canonical variable count matches the supplied values, projects a subvalue, and calls `instantiate_value`. The folder replaces canonical bound types, regions, and consts by indexing into `var_values`, while avoiding recursion when the value has no `HAS_CANONICAL_BOUND` flags. Clauses use caches keyed by relevant var-value prefixes.

## Dependencies

The file depends on `rustc_macros::extension`, `rustc_middle::ty` folding/visiting/cache APIs, `Canonical`, `CanonicalVarValues`, and `TyCtxt` caches for clauses.

## Integration Points

Canonical query setup, query response replay, and NLL query handling all use this instantiation layer to convert canonicalized results back into caller-specific terms.

## Risks

The variable count assertion protects against mismatched canonical values. Clause cache slicing depends on accurately computing the highest canonical var named in clauses. Incorrect replacement could leave canonical bounds in non-canonical contexts.

## Test/Build Signals

Signals come from canonical query tests, trait solver response replay, and cache behavior for param-env clauses. There are no direct local unit tests.
