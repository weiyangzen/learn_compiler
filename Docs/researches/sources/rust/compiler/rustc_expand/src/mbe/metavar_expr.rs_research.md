# Research: sources/rust/compiler/rustc_expand/src/mbe/metavar_expr.rs

## Purpose

This file parses meta-variable expressions used in macro RHS bodies, such as `${count($x)}`, `${ignore($x)}`, `${index()}`, `${len()}`, and `${concat(...)}`. It turns expression token streams into `MetaVarExpr` values consumed later by transcription.

## Important APIs and data structures

- `MetaVarExpr` is the parsed expression enum: `Concat`, `Count`, `Ignore`, `Index`, and `Len`.
- `MetaVarExpr::parse(input, outer_span, psess)` is the parser entry point.
- `MetaVarExpr::for_each_metavar` enumerates variables referenced by expressions for validation and repetition-size checking.
- `MetaVarExprConcatElem` describes `${concat(...)}` arguments: literal identifiers, string literals, or `$var` references.
- `RAW_IDENT_ERR` and `UNSUPPORTED_CONCAT_ELEM_ERR` centralize diagnostic text shared with transcription.

## Control flow

`MetaVarExpr::parse` reads an expression name, requires a parenthesized argument group, rejects trailing tokens outside the group, and dispatches by symbol. `parse_concat` accepts at least two comma-separated elements, with optional `$` before variable references. `parse_count` requires `$ident` and accepts an optional numeric depth. `ignore` requires exactly one `$ident`; `index` and `len` accept an optional depth and default to zero.

After a specific parser returns, `check_trailing_tokens` verifies the function-specific arity. Lower-level helpers parse identifiers, raw identifier rejection, unsuffixed integer depths, commas, and dollar signs.

## Dependencies

The parser depends on `rustc_ast` token and literal types, `rustc_ast_pretty::pprust` for readable token diagnostics, `rustc_errors::PResult`, `rustc_session::parse::ParseSess`, `rustc_span::{Ident, Span, Symbol, sym}`, and `crate::errors` for structured diagnostics.

## Integration points

`quoted.rs` calls `MetaVarExpr::parse` when it sees `${...}` in a macro body and applies feature gates. `macro_check.rs` uses `for_each_metavar` to validate referenced variables against LHS binders. `transcribe.rs` interprets the parsed enum, expanding counts, indices, lengths, ignored variables, and concatenated identifiers into output tokens.

## Risks

The accepted grammar is intentionally narrow. Raw identifiers are rejected for concat elements, concat currently supports only identifiers and string literals at parse time, and depth literals must be unsuffixed integers. Diagnostic spans depend on `iter_span` over remaining token streams, so error quality can regress if token grouping changes. `for_each_metavar` must be updated with any new expression variant that references metavariables, or compile-time validation and repetition lockstep checks will miss it.

## Test/build signals

Tests should cover every expression form, missing parentheses, extra arguments, invalid names, absent `$` before metavariables, raw identifiers, unsupported concat elements, too few concat arguments, and depth overflow or suffix errors. Build signals include derive encodability/decodability for the enum variants and agreement with `quoted.rs` and `transcribe.rs` pattern matches.
