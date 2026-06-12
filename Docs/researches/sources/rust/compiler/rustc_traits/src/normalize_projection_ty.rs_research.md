# Research: sources/rust/compiler/rustc_traits/src/normalize_projection_ty.rs

## Purpose
This file provides canonical alias normalization for trait projections, free aliases, and inherent projections.

## Important APIs/Data Structures
Providers are `normalize_canonicalized_projection`, `normalize_canonicalized_free_alias`, and `normalize_canonicalized_inherent_projection`. They return canonical `QueryResponse<NormalizationResult>`.

## Control Flow
Projection normalization enters a canonical trait query, invokes `normalize_projection_term`, registers resulting obligations, and evaluates them to catch cycles. Free alias normalization registers the alias item's own predicates and returns the instantiated type or const of the alias. Inherent projection normalization calls `normalize_inherent_projection` and registers its obligations.

## Dependencies
The file depends on `SelectionContext`, `PredicateObligations`, `ObligationCause`, canonical inference helpers, and normalization functions from `rustc_trait_selection::traits`.

## Integration Points
`provide` installs all alias-normalization providers. Type checking, rustdoc, monomorphization, and query normalization depend on consistent alias normalization behavior.

## Risks
Projection cycles can surface late, especially through opaques; the file reports cycle errors except under rustdoc. Free aliases must register predicates before returning the body or invalid aliases may normalize too freely.

## Test/Build Signals
Signals include associated type normalization tests, inherent associated type tests, recursive opaque/projection overflow regressions, and rustdoc normalization behavior for malformed items.
