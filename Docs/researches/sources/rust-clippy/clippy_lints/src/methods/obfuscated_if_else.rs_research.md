# Research: sources/rust-clippy/clippy_lints/src/methods/obfuscated_if_else.rs

## Purpose
This file implements `OBFUSCATED_IF_ELSE`, which rewrites boolean `then`/`then_some` chains followed by `unwrap_or`, `unwrap_or_else`, or `unwrap_or_default` into a clearer `if .. else ..` expression.

## Important APIs/Data Structures
The main API is `pub(super) fn check(cx, expr, then_recv, then_arg, then_method_name, unwrap)`. The `Unwrap` enum represents the final fallback form: `Or(&Expr)`, `OrElse(&Expr)`, or `OrDefault`. `Unwrap::arg` exposes fallback expressions for eagerness checks. The checker uses `switch_to_eager_eval` to decide applicability, `snippet_with_context` and `Sugg::hir_with_context` to build source-preserving replacements, and `get_parent_expr` to parenthesize suggestions when needed.

## Control Flow
The checker first verifies that the receiver of `then` or `then_some` has boolean type. It then determines whether the then and else expressions can be eagerly evaluated without changing behavior, setting applicability to machine-applicable only when both sides are safe. For `.then(...)`, it extracts the closure body; for `.then_some(...)`, it uses the argument directly. For `.unwrap_or_else(...)`, it accepts closures and path expressions, appending `()` for path fallbacks; for `.unwrap_or_default()`, it uses `Default::default()`. It formats `if <condition> { <then> } else { <else> }` and wraps it in parentheses if the original expression is the left operand of a binary expression.

## Dependencies
Dependencies include `clippy_utils::diagnostics::span_lint_and_sugg`, `clippy_utils::eager_or_lazy::switch_to_eager_eval`, `clippy_utils::source::snippet_with_context`, `clippy_utils::sugg::Sugg`, `clippy_utils::{get_parent_expr, sym}`, rustc HIR expressions, rustc symbols, and `super::OBFUSCATED_IF_ELSE`.

## Integration Points
`mod.rs` calls this checker from `.unwrap_or(...)`, `.unwrap_or_default()`, and `.unwrap_or_else(...)` arms when their receiver is a `.then(...)` or `.then_some(...)` call. It shares these arms with `manual_saturating_arithmetic`, `map_unwrap_or`, `manual_is_variant_and`, `map_unwrap_or_else`, `unnecessary_lazy_eval`, and literal unwrap checks, so matching stays scoped to the boolean `then` chain.

## Risks
The main risk is evaluation semantics. `then` and `unwrap_or_else` are lazy, while an `if` evaluates only one branch; the helper `switch_to_eager_eval` is used only to determine suggestion applicability, but extracted snippets must still preserve branch laziness through the `if`. Path fallbacks in `unwrap_or_else` are rewritten as `path()`, which is correct only for callable paths accepted by the match. Parentheses around binary contexts are necessary to avoid parse changes.

## Test/Build Signals
Tests should cover `then_some().unwrap_or`, `then().unwrap_or`, `unwrap_or_else` with closure and function path, `unwrap_or_default`, binary-expression contexts, non-bool receivers, and side-effecting arguments that downgrade applicability. Build risks involve HIR closure body access, parent expression lookup, and eager/lazy utility behavior.
