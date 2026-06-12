# Research: sources/rust/compiler/rustc_builtin_macros/src/pattern_type.rs

## Purpose
This file implements the `pattern_type!` built-in macro, producing an AST pattern type from syntax shaped like `<type> is <pattern>` or `<type> is !null`.

## Important APIs/data structures
The entry point is `expand`, which returns a `MacEager::ty` containing `ast::TyKind::Pat`. `parse_pat_ty` parses the input and returns `(Box<Ty>, Box<TyPat>)`. `pat_to_ty_pat` converts supported AST patterns into `TyPatKind`, primarily ranges, OR-patterns, errors, parentheses, and the special `NotNull` case.

## Control flow
`expand` delegates to `parse_pat_ty` and returns a dummy result on parse errors. `parse_pat_ty` parses a type, requires the `is` keyword, parses either `!null` into `TyPatKind::NotNull` or a pattern via the parser, then rejects trailing tokens. Unsupported pattern forms become `TyPatKind::Err` after emitting a span error.

## Dependencies
The module depends on rustc parser APIs, `rustc_ast` pattern/type representations, `rustc_parse::exp` token expectations, and macro result helpers from `rustc_expand::base`.

## Integration points
`lib.rs` registers `pattern_type` as a legacy bang macro. Later type-checking and lowering stages consume the generated `TyKind::Pat` and `TyPat` nodes.

## Risks
Only a small subset of pattern syntax is converted. Parser recovery settings are important because pattern grammar ambiguity can affect macro diagnostics. Unsupported patterns deliberately preserve an error node so later stages can continue after reporting.

## Test/build signals
No in-file tests exist. Expected validation comes from parser/UI tests for accepted range, OR, parenthesized, `!null`, invalid, and trailing-token forms.
