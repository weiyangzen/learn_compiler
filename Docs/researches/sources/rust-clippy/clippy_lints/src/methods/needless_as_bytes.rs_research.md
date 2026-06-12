# Research: sources/rust-clippy/clippy_lints/src/methods/needless_as_bytes.rs

## Purpose
This file implements `NEEDLESS_AS_BYTES`, detecting string chains such as `s.as_bytes().len()`, `s.as_bytes().is_empty()`, and equivalent `.bytes()` forms where `len()` or `is_empty()` can be called directly on the string.

## Important APIs/Data Structures
The checker API is `pub fn check(cx, prev_method, method, prev_recv, span)`. `prev_method` is the redundant method, usually `as_bytes` or `bytes`; `method` is the final method, `len` or `is_empty`; `prev_recv` is the original string receiver. It uses `expr_ty_adjusted(...).peel_refs()` to validate `String` or `str`, `Sugg::hir_with_context` to reconstruct the receiver expression, and `span_lint_and_sugg` with the accumulated applicability.

## Control Flow
The dispatcher calls this checker when `.len()` or `.is_empty()` has a receiver that is itself `.as_bytes()` or `.bytes()`. The checker peels references from the original receiver's adjusted type. If it is a `String` lang item or `str`, it builds a replacement of the form `<receiver>.<method>()` and emits a diagnostic over the full method-chain span. Non-string receivers return without linting.

## Dependencies
Dependencies are `clippy_utils::diagnostics::span_lint_and_sugg`, `clippy_utils::sugg::Sugg`, `clippy_utils::res::MaybeDef`, rustc `LangItem::String`, HIR expressions, symbols, spans, and `super::NEEDLESS_AS_BYTES`.

## Integration Points
`mod.rs` calls this from the `.is_empty()` and `.len()` match arms after recognizing the previous method with `method_call(recv)`. It shares the `.as_bytes()` area with `sliced_string_as_bytes` and `.as_str()` simplification with `redundant_as_str`, so the dispatch order determines which lint sees a chain.

## Risks
The lint intentionally treats `str::len()` as byte length, which is correct but often confused with character count; diagnostics should avoid implying character length. Suggestions depend on source snippets; macro-expanded or complex receivers can downgrade applicability through `Sugg`. The checker must keep the type gate strict because many byte iterators or byte slices also expose `len()` and `is_empty()` but are not redundant string conversions.

## Test/Build Signals
UI tests should include string literals, `String`, references to strings, `.as_bytes().len()`, `.bytes().len()`, `.as_bytes().is_empty()`, and non-string byte slices that must not lint. Expected stderr should show direct string method calls and machine applicability when snippets are simple. Build sensitivity is low aside from rustc lang-item/type API changes.
