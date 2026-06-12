# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/obfuscated_if_else.rs

## Purpose
This helper implements `OBFUSCATED_IF_ELSE`, warning when boolean `then`/`then_some` chains followed by `unwrap_or`, `unwrap_or_else`, or `unwrap_or_default` are clearer as an explicit `if .. else ..`.

## Important APIs/Data Structures
- `check(cx, expr, then_recv, then_arg, then_method_name, unwrap)` is the entry point.
- `Unwrap` represents the fallback form: `Or(expr)`, `OrElse(expr)`, or `OrDefault`.
- `switch_to_eager_eval` determines suggestion applicability when converting lazy closures to eager branches.
- `snippet_with_context` and `Sugg::hir_with_context` build context-aware branch snippets.

## Control Flow
The check first requires the receiver before `.then`/`.then_some` to be `bool`. It computes whether the then and else branches can be eagerly evaluated without changing semantics, using `MachineApplicable` only when both are safe. It extracts the then branch from a `.then` closure body or directly from a `.then_some` argument. The else branch comes from `unwrap_or`, from a closure or path for `unwrap_or_else`, or from `Default::default()` for `unwrap_or_default`.

It formats `if <condition> { <then> } else { <else> }`. If the original chain is the left operand of a binary expression, the suggestion is wrapped in parentheses so it parses correctly.

## Dependencies
The helper depends on Clippy diagnostics, eager/lazy evaluation analysis, snippet helpers, parent-expression lookup, HIR expression kinds, `LateContext`, and symbols for `then` and `then_some`.

## Integration Points
`mod.rs` invokes this helper from `.unwrap_or`, `.unwrap_or_else`, and `.unwrap_or_default` when their receiver is a `.then` or `.then_some` call. The dispatcher packages the fallback form into `Unwrap`.

## Risks
Changing lazy closures to eager `if` branch expressions can alter evaluation if the snippet extraction or eager-safety analysis is wrong. The helper reduces this risk by downgrading applicability to `MaybeIncorrect` unless eager conversion is known safe. It only handles specific closure/path forms for `unwrap_or_else`, skipping more complex cases.

## Test/Build Signals
Tests should cover `then`, `then_some`, each unwrap variant, closure and path fallbacks, binary-expression parenthesization, non-bool receivers, and side-effecting lazy branches that must be `MaybeIncorrect`. Build signals include HIR closure-body access and parent-expression APIs.

