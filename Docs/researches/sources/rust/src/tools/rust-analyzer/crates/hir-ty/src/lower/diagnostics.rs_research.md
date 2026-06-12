# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/lower/diagnostics.rs

## Purpose
This file declares diagnostic data types emitted while lowering HIR type references and paths into solver types. It is intentionally structural: other lowering code creates these values, and later diagnostic layers can render them with source locations.

## Important APIs/data structures
- `TyLoweringDiagnostic` pairs a `TypeRefId` source with `TyLoweringDiagnosticKind`.
- `TyLoweringDiagnosticKind` currently wraps `PathLoweringDiagnostic`.
- `GenericArgsProhibitedReason` classifies why generic arguments are invalid on a path segment.
- `PathGenericsSource` distinguishes generic arguments on a path segment from those on an associated type binding.
- `PathLoweringDiagnostic` enumerates path-lowering failures such as prohibited generics, parenthesized args on non-`Fn` traits, wrong generic counts, wrong ordering, elided lifetime issues, missing lifetimes, and defaults referring to `Self`.
- `IncorrectGenericsLenKind` distinguishes lifetime count errors from type/const count errors.

## Control flow
There is no executable lowering logic in this file. `lower.rs` and `lower/path.rs` construct these enum variants when they detect invalid generic arguments, lifetime elision failures, or path generic mismatches. `TyLoweringContext::push_diagnostic` stores them in the current `TyLoweringResult`.

## Dependencies
The file depends only on `hir_def::type_ref::TypeRefId` and `hir_def::{GenericDefId, GenericParamId}`. This keeps diagnostics independent of solver internals and easy to transport with lowered results.

## Integration points
`TyLoweringDiagnostic` is re-exported from the crate root through `lower::diagnostics::*`. Query results such as lowered item types, impl self types, field types, generic predicates, defaults, and callable signatures can include these diagnostics. Path lowering uses `PathGenericsSource` and `GenericArgsProhibitedReason` to preserve enough context for precise later messages.

## Risks
Because this file is only data declarations, the main risk is schema drift: adding path-lowering checks elsewhere requires new variants or careful reuse of existing ones. Diagnostics carry numeric segment/argument indices, so rendering code must interpret them consistently with the path-lowering code that produced them.

## Test/build signals
There are no local tests. Coverage is indirect through lowering and diagnostics tests that assert emitted type/path errors. Build failures catch missing match arms when variants change.
