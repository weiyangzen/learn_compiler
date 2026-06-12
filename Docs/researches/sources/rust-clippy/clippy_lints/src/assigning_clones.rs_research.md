# Research: sources/rust-clippy/clippy_lints/src/assigning_clones.rs

## Purpose
This file implements `ASSIGNING_CLONES`, a pedantic lint suggesting `clone_from` or `clone_into` instead of assigning the result of `clone` or `to_owned`.

## Important APIs/data structures
`AssigningClones` stores `Msrv`. Internal enums `CloneTrait` and `CallKind` distinguish `Clone` vs `ToOwned` and method vs UFCS calls. Helpers `clone_source_borrows_from_dest` and `build_sugg` handle safety and suggestion construction.

## Control flow
`check_expr` matches assignments whose RHS is `clone` or `to_owned`, rejects macros, checks trait identity and MSRV, resolves the implementation, ensures the destination is initialized, confirms custom `clone_from`/`clone_into` exists and is not the current implementation, rejects borrow conflicts using MIR, skips tests, and emits a replacement suggestion.

## Dependencies
It depends on HIR, MIR borrow analysis utilities, rustc instance resolution, trait diagnostic items, MSRV for `clone_into`, and Clippy suggestion utilities.

## Integration points
The lint runs as a late pass and relies on type-checked HIR plus enclosing MIR for correctness.

## Risks
The analysis is conservative around initialization, derived impls, macros, tests, and borrow conflicts. Suggestion applicability is often unspecified because expression syntax can be complex.

## Test/build signals
UI tests should cover method and UFCS forms, dereferenced LHS cases, `Clone` and `ToOwned`, derived impl exclusions, borrow-conflict exclusions, and MSRV gating.
