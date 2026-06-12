# Research: sources/rust/src/tools/clippy/clippy_lints/src/unit_types/unit_arg.rs

## Purpose
This helper implements `UNIT_ARG`, detecting non-literal unit-valued arguments passed to functions or methods and suggesting clearer sequencing or explicit `()`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check(cx, expr)`. Helpers include `lint_unit_args`, `is_questionmark_desugar_marked_call`, `is_expr_default_nested`, `get_expr_snippet`, `get_expr_snippet_with_type_certainty`, and `fmt_stmts_and_call`.

## Control Flow
The helper skips expansion spans and `?` desugar calls, extracts call or method-call arguments including the receiver, filters arguments typed as unit but not literal `()`, and emits suggestions. Suggestions either replace empty/default unit arguments with `()` or move nontrivial unit expressions before the call and replace their argument positions with `()`.

## Dependencies
It depends on source text extraction, indentation/reindent utilities, `Sugg`, expression type certainty, default-expression recognition, empty-block recognition, proc-macro filtering, and `unit_types/utils::is_unit_literal`.

## Integration Points
`unit_types/mod.rs` calls this helper from `UnitTypes::check_expr` after `unit_cmp`.

## Risks
Generated suggestions can be complex, especially for expressions where type inference is uncertain or where the call is nested inside another expression and needs block wrapping. The code avoids some desugaring and proc-macro cases.

## Test/Build Signals
Tests should cover function calls, method receivers, empty blocks, default calls, trailing semicolon blocks, nested call contexts, type-uncertain expressions, `?` desugaring, and proc macros. Build risk is moderate around source-span utilities and HIR call shapes.
