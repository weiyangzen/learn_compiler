# Research: sources/rust-clippy/clippy_lints/src/methods/needless_option_take.rs

## Purpose
This file implements `NEEDLESS_OPTION_TAKE`, detecting `Option::take()` calls on temporary `Option` values. Since `take` writes `None` back into the receiver, calling it on a temporary has no useful mutation effect.

## Important APIs/Data Structures
The checker API is `pub(super) fn check(cx, expr, recv)`. `is_expr_option` verifies the receiver type is `Option`. `source_of_temporary_value` inspects the receiver HIR after `peel_borrows` and returns the symbol for the function or method that produced the temporary. Diagnostics use `span_lint_and_then`, a note explaining the temporary source, and a span suggestion that removes the `.take()` suffix.

## Control Flow
The checker runs for zero-argument `.take()` calls. It requires that the receiver is not a syntactic place expression, that its type is `Option`, and that the receiver source can be traced to a function call or method call. `source_of_temporary_value` handles path calls, type-relative calls, and method calls. When matched, the lint emits a diagnostic over the whole call and suggests deleting the span from the receiver end to the call end.

## Dependencies
Dependencies are `clippy_utils::diagnostics::span_lint_and_then`, `clippy_utils::res::MaybeDef`, rustc HIR `ExprKind` and `QPath`, rustc symbols, `LateContext`, and `super::NEEDLESS_OPTION_TAKE`.

## Integration Points
`mod.rs` routes this checker from `(sym::take, [])`, while iterator `.take(arg)` uses a different arm. The method name alone is ambiguous, so this file performs the `Option` type gate. It integrates with HIR expression classification to distinguish temporaries from assignable places.

## Risks
The lint is intentionally limited to temporaries with an identifiable call source; other temporaries may be missed. Syntactic-place detection is central: if rustc changes what counts as a place, the lint could either miss cases or warn on a receiver where `take` has meaningful state mutation. Removing `.take()` changes the expression from `Option<T>` returned by value to the original temporary `Option<T>`, which is intended for these cases but should stay type-checked by UI tests.

## Test/Build Signals
Tests should cover `foo().take()`, `Type::make().take()`, `x.as_ref().take()`, borrowed temporaries, local variables where `take` is meaningful, and non-`Option` `.take()` methods. Expected output should include the note naming the temporary-producing function and a machine-applicable deletion suggestion. Build risks are around HIR path shapes and `is_syntactic_place_expr`.
