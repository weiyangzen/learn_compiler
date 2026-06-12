# Research: sources/rust/src/tools/clippy/clippy_lints/src/from_over_into.rs

## Purpose
Implements `FROM_OVER_INTO`, suggesting `From<T> for U` instead of manual `Into<U> for T` because `From` provides `Into` automatically.

## Important APIs/Data Structures
`FromOverInto` stores MSRV. `SelfFinder` walks the implementation body to collect `Self` and `self` spans and reject unsafe replacements. `convert_to_from` builds multipart suggestions.

## Control Flow
`check_item` matches local single-item `impl Into<T> for U`, verifies the diagnostic `Into` trait, rejects opaque target types, requires the coherence MSRV, and skips cases with blanket `From` conflicts. The converter rewrites the trait name, generic target/self types, method name, parameter name/type, return type, and body `Self`/`self` uses when safe.

## Dependencies
Uses Clippy MSRV, macro locality checks, HIR visitors, source text spans, rustc trait refs, non-blanket impl queries, and diagnostic item symbols.

## Integration Points
Runs as a late item lint and respects Rust coherence behavior through MSRV gating and conflict detection.

## Risks
Multipart rewrites are complex and intentionally skipped for self aliases, macro spans, existing `val` bindings, or non-path `Self` replacements. Orphan-rule guidance is conditional.

## Test/Build Signals
Tests should cover simple Into impls, foreign target help, blanket From conflicts, self aliases, body `self`/`Self` rewrites, explicit return types, macro spans, existing `val`, MSRV gating, and opaque types.
