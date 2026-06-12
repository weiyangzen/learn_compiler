# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/needless_option_take.rs

## Purpose
This helper implements `NEEDLESS_OPTION_TAKE`, warning when `Option::take()` is called on a temporary `Option`. Since `take` writes `None` back into its receiver, calling it on a temporary has no lasting effect.

## Important APIs/Data Structures
- `check(cx, expr, recv)` is the entry point.
- `is_expr_option` checks whether the receiver type is the `Option` diagnostic item.
- `source_of_temporary_value` returns a symbol naming the function or method that produced the temporary.
- Diagnostics use `span_lint_and_then` with a note and a targeted removal suggestion.

## Control Flow
The check requires the receiver not to be a syntactic place expression, the receiver type to be `Option`, and the temporary source to be identifiable as a call or method call. It then emits a lint on the full expression, notes that the source function creates a temporary, and suggests removing the `.take()` suffix by replacing the span from the receiver end to the full expression end with an empty string.

## Dependencies
The module depends on HIR expression forms for calls, method calls, paths, and type-relative paths; `MaybeDef` for diagnostic type matching; `LateContext` type information; and `rustc_span::sym::Option`.

## Integration Points
`mod.rs` invokes this helper for zero-argument `.take()` method calls. That branch is distinct from iterator `.take(arg)`, which is handled elsewhere.

## Risks
The check is intentionally narrow: it only lints non-place temporaries whose source name can be extracted. Complex temporary expressions may be skipped. The diagnostic note uses the first visible function/path segment, which is helpful but may be approximate for associated or fully qualified calls.

## Test/Build Signals
Tests should cover `.as_ref().take()`, direct function-call temporaries returning `Option`, method-call temporaries, place expressions that should not lint, and non-`Option` `take` methods. Build signals include HIR path shape compatibility and span slicing for the removal suggestion.

