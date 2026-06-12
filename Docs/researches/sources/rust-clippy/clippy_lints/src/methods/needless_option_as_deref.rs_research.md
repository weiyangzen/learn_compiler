# Research: sources/rust-clippy/clippy_lints/src/methods/needless_option_as_deref.rs

## Purpose
This file implements `NEEDLESS_OPTION_AS_DEREF`, detecting no-op `Option::as_deref` or `Option::as_deref_mut` calls where the output type is identical to the receiver type, such as `Option<&T>::as_deref()`.

## Important APIs/Data Structures
The checker API is `pub(super) fn check(cx, expr, recv, name)`. It uses `typeck_results().expr_ty` to compare the call expression type with the receiver type, `is_diag_item(cx, sym::Option)` to verify the result is an `Option`, and `SpanRangeExt::get_source_text` to produce a replacement. For `as_deref_mut`, it also uses `recv.is_syntactic_place_expr`, `basic_res`, and `local_used_after_expr` to avoid removing a mutable borrow when the local is used later.

## Control Flow
The checker obtains the outer call type and verifies it is an `Option` equal to the receiver's type. For `as_deref_mut` on a syntactic place, it requires the receiver to resolve to a local binding and skips linting if that local is used after the receiver expression. If these gates pass, it suggests replacing the full call with the receiver source text.

## Dependencies
Dependencies include `clippy_utils::diagnostics::span_lint_and_sugg`, `clippy_utils::source::SpanRangeExt`, `clippy_utils::usage::local_used_after_expr`, `clippy_utils::res::{MaybeDef, MaybeResPath}`, rustc HIR `Expr`, `Res`, `LateContext`, `Symbol`, and `super::NEEDLESS_OPTION_AS_DEREF`.

## Integration Points
`Methods::check_methods` calls this checker from the `(sym::as_deref | sym::as_deref_mut, [])` arm. The central dispatcher provides macro filtering and the method symbol. The lint integrates with rustc type equality rather than only syntax, allowing it to catch aliases and reference forms that preserve the same `Option` type.

## Risks
The `unwrap()` on receiver source text assumes source extraction succeeds after dispatcher filtering; unusual spans could still be fragile. The mutable variant has borrow/usage subtleties: removing `as_deref_mut` can affect temporary mutable borrow lifetime, so the `local_used_after_expr` guard is important. Strict type equality avoids false positives but may miss semantically redundant conversions if inference or aliases produce non-identical types.

## Test/Build Signals
Tests should cover `Option<&T>::as_deref()`, `Option<&mut T>::as_deref_mut()`, locals used after mutable calls, non-no-op deref cases that change type, and macro-expanded receivers. Expected diagnostics should be machine-applicable only when the source replacement is clear. Build sensitivity centers on `basic_res`, syntactic place classification, and local usage analysis APIs.
