# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/needless_option_as_deref.rs

## Purpose
This helper implements `NEEDLESS_OPTION_AS_DEREF`, warning when `Option::as_deref` or `Option::as_deref_mut` does not change the `Option` type, for example when the option already contains a reference-like value.

## Important APIs/Data Structures
- `check(cx, expr, recv, name)` is called for `as_deref` and `as_deref_mut`.
- Type comparison uses `expr_ty(expr)` and `expr_ty(recv)`.
- `recv.is_syntactic_place_expr`, `basic_res`, and `local_used_after_expr` protect mutable cases.
- `SpanRangeExt::get_source_text` supplies the receiver text for the replacement.

## Control Flow
The check confirms that the result is an `Option` and that the result type equals the receiver type. For `as_deref_mut`, if the receiver is a syntactic place expression, it requires a local binding and suppresses the lint when that binding is used after the expression. If safe, it suggests replacing the whole method call with the receiver source text.

## Dependencies
Dependencies include Clippy diagnostic/source utilities, `MaybeDef` and `MaybeResPath`, HIR expression resolution, `rustc_hir::def::Res`, `LateContext`, and the `Option` diagnostic symbol.

## Integration Points
`mod.rs` invokes this helper for zero-argument `.as_deref()` and `.as_deref_mut()` method calls, passing the method symbol so the helper can apply the extra mutable-use guard.

## Risks
The mutable variant is riskier because replacing a method call with the receiver can affect borrow timing. The `local_used_after_expr` guard reduces this risk but also means some true positives are intentionally skipped. The final suggestion unwraps source text directly, so it assumes source is available after dispatcher filtering.

## Test/Build Signals
Tests should include no-op `as_deref`, no-op `as_deref_mut`, mutable receiver later used, non-local receiver forms, and cases where deref actually changes the type. Build signals include resolution APIs for local bindings and source-text extraction.

