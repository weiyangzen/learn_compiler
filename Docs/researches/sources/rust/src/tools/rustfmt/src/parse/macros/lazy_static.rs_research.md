# Research: sources/rust/src/tools/rustfmt/src/parse/macros/lazy_static.rs

## Purpose
This file parses `lazy_static!` macro bodies into structured static-ref declarations so rustfmt can format them using normal AST fragments.

## Important APIs/data structures
`parse_lazy_static` returns a vector of `(Visibility, Ident, Ty, Expr)` tuples for parsed entries. A local `parse_or!` macro centralizes error cancellation and parse-session error reset.

## Control flow
The parser loops until EOF, parsing visibility, `static`, `ref`, identifier, colon, type, equals, expression, and semicolon. Required rustc parser failures return `None`; several `eat_*` calls remain permissive and are noted by a FIXME.

## Dependencies
It uses `build_parser`, `RewriteContext`, rustc AST and token stream types, `rustc_parse::exp`, and parser diagnostics reset APIs.

## Integration points
Macro rewriting can use the structured tuples to format `lazy_static!` contents more like ordinary Rust declarations.

## Risks
Some expected tokens are consumed with `eat_*` and do not currently fail hard, so malformed macro bodies may be formatted when they should be rejected. Parser API changes can affect the tuple extraction contract.

## Test/build signals
Tests should cover multiple lazy statics, visibility variants, type/expression parse failures, missing punctuation, and malformed inputs that should not be formatted.
