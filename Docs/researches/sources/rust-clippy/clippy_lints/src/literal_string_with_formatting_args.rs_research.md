# Research: sources/rust-clippy/clippy_lints/src/literal_string_with_formatting_args.rs

## Purpose
This file implements `LITERAL_STRING_WITH_FORMATTING_ARGS`, a nursery lint that detects ordinary string literals containing formatting placeholders outside formatting macros. It targets cases like passing `"{value:?}"` to APIs that will not format the variable.

## Important APIs/data structures
The pass is `LiteralStringWithFormattingArg`, declared with `declare_lint_pass!`. `emit_lint` validates candidate spans against the enclosing MIR debug info so named placeholders are only linted when the name corresponds to a local variable. The checker uses `rustc_parse_format::Parser`, `Piece::NextArgument`, `ParseMode::Format`, and `rustc_lexer::is_ident`.

## Control flow
`check_expr` returns early for expansion and dummy spans, then filters to cooked or raw string literals. It accounts for delimiter width with an offset (`add`) so reported spans align with the original source. It parses the literal as a format string, recovers from parser errors by advancing to the next character boundary, and records argument-like spans. Empty `{}` is ignored, unicode escapes such as `\u{...}` are avoided, bare identifiers are checked as possible locals, and colon-only placeholders like `{:?}` are still considered. `emit_lint` emits singular or plural diagnostics after MIR-based validation.

## Dependencies
The module depends on HIR expressions, AST literal kinds, rustc format parser internals, source byte positions, `clippy_utils::mir::enclosing_mir`, and proc-macro detection through `is_from_proc_macro`.

## Integration points
It is a late lint because it needs HIR expression context and MIR variable debug information. It integrates with string literal parsing but intentionally does not inspect macro arguments, where formatting placeholders may be correct.

## Risks
Format parser recovery is approximate around invalid format syntax, so malformed strings can produce false negatives. MIR local-name validation reduces false positives for named captures, but debug info shape and macro expansion spans influence behavior. Raw string delimiter offset handling must stay aligned with rustc span semantics.

## Test/build signals
Tests should cover cooked and raw strings, named captures, debug-only names that are not locals, `{:?}` placeholders, `{}` exclusions, unicode escapes, malformed format strings, proc macro/external macro spans, and multi-placeholder diagnostics.
