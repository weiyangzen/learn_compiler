# Research: sources/rust/src/tools/clippy/clippy_lints/src/infallible_try_from.rs

## Purpose
This file implements `INFALLIBLE_TRY_FROM`, warning when a manual `TryFrom` implementation uses an uninhabited `Error` type and therefore should usually be a `From` implementation.

## Important APIs/Data Structures
`InfallibleTryFrom` is a `LateLintPass`. `check_item` inspects impl items, resolves `TryFrom`, iterates associated type items named `Error`, and checks whether the associated error type is inhabited.

## Control Flow
The pass skips non-impl items and non-trait impls, then requires the implemented trait to be diagnostic `TryFrom`. For each associated `type Error`, it obtains the normalized type and calls `is_inhabited_from`. Uninhabited errors produce a multispan diagnostic labeling both the impl and the associated type span.

## Dependencies
The implementation depends on rustc associated item queries, diagnostic item lookup for `TryFrom`, type habitation checks, HIR impl-item access, and `MultiSpan`.

## Integration Points
This standalone suspicious lint reports at impl level and does not attempt an automatic rewrite to `From`.

## Risks
Uninhabited type detection relies on compiler type information and environment. The lint intentionally focuses on infallibility; it does not validate the function body or prove conversion semantics.

## Test/Build Signals
Tests should cover `Infallible`, custom uninhabited enums, inhabited error types, associated type aliases, non-`TryFrom` traits, generic impls, and diagnostics labeling the `Error` type.
