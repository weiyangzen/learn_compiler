# Research: sources/rust-clippy/clippy_lints/src/methods/string_lit_chars_any.rs

## Purpose
Detects `chars().any(...)` patterns on string literals that can be simplified to string methods or direct comparisons.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. It inspects literal strings, closure parameters, binary comparisons, and MSRV-sensitive string-pattern APIs.

## Control Flow
The check rejects proc-macro spans, confirms the receiver is a string literal, and analyzes the `any` predicate for simple character equality or equivalent forms. When supported by MSRV and source spans, it emits a replacement such as `contains`.

## Dependencies
Uses constant/literal HIR inspection, MSRV, type-based definition lookup, `itertools::Itertools` for analysis helpers, source range extraction, and diagnostics.

## Integration Points
Emits `STRING_LIT_CHARS_ANY`. It is triggered from method-chain analysis around `chars().any(...)`.

## Risks
Unicode, escaping, and closure pattern variants make exact equivalence nontrivial. Macro-generated literals are avoided.

## Test/Build Signals
Tests should include simple char comparisons, reversed comparisons, non-literal receivers, Unicode and escapes, proc macro spans, and MSRV gates.
