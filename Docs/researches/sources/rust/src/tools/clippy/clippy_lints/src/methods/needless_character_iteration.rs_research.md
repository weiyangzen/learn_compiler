# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/needless_character_iteration.rs

## Purpose
This helper implements `NEEDLESS_CHARACTER_ITERATION`, which detects string ASCII checks written through character iteration, such as `s.chars().all(|c| c.is_ascii())` or `s.chars().any(|c| !c.is_ascii())`, and suggests `s.is_ascii()`.

## Important APIs/Data Structures
- `check(cx, call_expr, recv, closure_arg, is_all)` is called for `.all` and `.any`.
- `handle_expr` recursively analyzes closure bodies, including blocks with binding chains and unary negation.
- `peels_expr_ref` strips address-of expressions for function-call forms such as `char::is_ascii(&c)`.
- `get_last_chain_binding_hir_id` from `super::utils` tracks simple let-binding chains.
- `SpanRangeExt::get_source_text` obtains the source before `.chars()` for the final suggestion.

## Control Flow
The entry point requires the predicate argument to be a closure, the receiver to be a `.chars()` call, and the original string receiver type to be `str`. It then expands the lint span from the original receiver through the `.all`/`.any` call and sends the closure body to `handle_expr`.

`handle_expr` accepts direct `c.is_ascii()` calls, `char::is_ascii(c)`/`char::is_ascii(&c)` calls, blocks containing only let bindings plus a final expression, and nested negation. It warns only when the polarity matches the iterator method: `.all(|c| c.is_ascii())` and `.any(|c| !c.is_ascii())` are equivalent to positive/negative string `is_ascii()` checks.

## Dependencies
The helper depends on HIR expression/closure/block shapes, type information for `str` and `char`, diagnostic symbols (`chars`, `is_ascii`, `char_is_ascii`), source extraction helpers, and Clippy's `peel_blocks`.

## Integration Points
`mod.rs` calls this helper from the `.all` branch with `is_all = true` and from the `.any` branch with `is_all = false`. It receives the outer call expression, the `.all`/`.any` receiver, and the closure predicate.

## Risks
The lint intentionally avoids complex blocks with non-let statements to reduce false positives. Binding-chain handling depends on the utility recognizing simple rebindings. Source extraction must find the text before `.chars()`; otherwise no suggestion is emitted. Polarity handling is subtle because `all(is_ascii)` and `any(!is_ascii)` produce opposite final suggestions.

## Test/Build Signals
Tests should cover method-call and function-call `is_ascii`, negated predicates, `.all` versus `.any`, blocks with simple bindings, blocks with side-effecting statements that should not lint, and non-`str` receivers. Build signals include compatibility with HIR closure fields and `ty::Char` matching.

