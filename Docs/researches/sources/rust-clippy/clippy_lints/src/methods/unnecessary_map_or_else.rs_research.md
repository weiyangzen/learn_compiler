# Research: sources/rust-clippy/clippy_lints/src/methods/unnecessary_map_or_else.rs

## Purpose
Detects `map_or_else` calls where the fallback closure is unnecessary and a simpler method can be used.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving lint identity, expression, default argument, map argument, and the replacement method metadata from the caller.

## Control Flow
The check identifies simple closures or known fallback shapes that can be represented by a direct method call. It emits a diagnostic on the full expression and suggests the simpler method form.

## Dependencies
Uses HIR closure inspection, diagnostics with suggestions, and source snippets.

## Integration Points
Emits a lint supplied by the caller, allowing reuse for multiple map-or-else simplification cases.

## Risks
Lazy fallback semantics differ from eager evaluation. The caller and this module must ensure suggested replacements do not introduce side effects or inference changes.

## Test/Build Signals
Tests should cover simple fallbacks, parameter-using closures, type-inference-sensitive closures, and each lint variant routed through this helper.
