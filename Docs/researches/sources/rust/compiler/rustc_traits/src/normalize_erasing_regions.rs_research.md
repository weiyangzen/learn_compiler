# Research: sources/rust/compiler/rustc_traits/src/normalize_erasing_regions.rs

## Purpose
This file provides normalization after erasing or anonymizing regions. It normalizes a generic argument-like value and rejects cases where non-region obligations or unresolved inference remain.

## Important APIs/Data Structures
The provider is `try_normalize_generic_arg_after_erasing_regions`, backed by `try_normalize_after_erasing_regions`. It uses `PseudoCanonicalInput<T>`, `QueryNormalizeExt`, `Normalized`, and `NoSolution`.

## Control Flow
The query builds an inference context from the typing environment, calls `query_normalize`, asserts that generated obligations are only region outlives predicates, resolves variables, erases and anonymizes regions, and rejects unresolved inference for the old solver. The next solver path asserts no inference remains.

## Dependencies
The file depends on `TyCtxtInferExt`, `TypeFoldable`, `TypeVisitableExt`, `ObligationCause`, and the trait-selection query-normalization extension.

## Integration Points
This provider supports code paths that need normalized monomorphic values where regions are irrelevant, including codegen-oriented queries.

## Risks
The assertion that normalization obligations are only outlives predicates is a key invariant. If normalization starts producing trait, projection, or const obligations, this query would either panic or erase information unsafely. Old-solver overflow can manifest as unconstrained inference and is mapped to `NoSolution`.

## Test/Build Signals
Signals include normalization tests for associated types and consts after region erasure, plus regression tests where overflow does not leak inference variables into query results.
