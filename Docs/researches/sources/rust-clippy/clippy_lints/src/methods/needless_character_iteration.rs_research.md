# Research: sources/rust-clippy/clippy_lints/src/methods/needless_character_iteration.rs

## Purpose
This file implements `NEEDLESS_CHARACTER_ITERATION`, which identifies ASCII checks written as character iteration, such as `s.chars().all(|c| c.is_ascii())` or `s.chars().any(|c| !c.is_ascii())`, and suggests `s.is_ascii()`.

## Important APIs/Data Structures
The main entry is `pub(super) fn check(cx, call_expr, recv, closure_arg, is_all)`. Internal helpers include `peels_expr_ref` for removing `&` layers from function-call arguments and `handle_expr`, a recursive closure-body analyzer. The checker uses HIR `Closure`, `ExprKind`, `StmtKind`, `UnOp::Not`, `HirId`, and `ty::Char`, plus `SpanRangeExt::get_source_text` for suggestion construction. It also uses `utils::get_last_chain_binding_hir_id` to follow simple binding chains inside closure blocks.

## Control Flow
`check` runs for `.all(...)` and `.any(...)` calls. It verifies the argument is a closure, the receiver is a `.chars()` call, and the original receiver type is `str`. It finds the original string snippet before `.chars()` and passes the closure body to `handle_expr`. `handle_expr` recognizes method calls to `char::is_ascii`, direct calls to the `char_is_ascii` diagnostic item, unary `!`, and block bodies made only of `let` statements followed by a binding-chain expression. The `revert != is_all` condition distinguishes `all(is_ascii)` from `any(!is_ascii)` so negation is preserved correctly in the suggestion.

## Dependencies
This lint depends on `clippy_utils::diagnostics::span_lint_and_sugg`, `clippy_utils::source::SpanRangeExt`, `clippy_utils::{peel_blocks, sym}`, `clippy_utils::res::{MaybeDef, MaybeQPath, MaybeResPath}`, rustc HIR closure structures, rustc type information, and `super::NEEDLESS_CHARACTER_ITERATION`.

## Integration Points
`Methods::check_methods` calls it from `.all(...)` with `is_all = true` and `.any(...)` with `is_all = false`. It coexists with other `.all`/`.any` method-chain lints such as `iter_overeager_cloned`, `map_all_any_identity`, `string_lit_chars_any`, and `manual_contains`, so it must be specific to `str.chars()` and `char::is_ascii`.

## Risks
Closure analysis is intentionally narrow. Blocks with non-let statements are skipped to avoid changing behavior, so valid but more complex cases are missed. Negation handling must stay exact; otherwise `.any(|c| c.is_ascii())` and `.all(|c| !c.is_ascii())` could be incorrectly rewritten. Source-text extraction can fail, and binding-chain tracking can produce false negatives if the closure uses aliases not covered by `get_last_chain_binding_hir_id`.

## Test/Build Signals
Tests should cover `.all(|c| c.is_ascii())`, `.any(|c| !c.is_ascii())`, direct `char::is_ascii(c)` calls, reference arguments, simple let-binding chains, and closures with side-effecting statements that must not lint. Expected suggestions should include `!s.is_ascii()` only for negated semantic cases. Build risks are tied to HIR closure representation and diagnostic item names.
