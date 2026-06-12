# Research: sources/rust/compiler/rustc_lint/src/macro_expr_fragment_specifier_2024_migration.rs

## Purpose

This file implements the `edition_2024_expr_fragment_specifier` early lint. Its purpose is edition migration: find macro matcher fragments written as `$x:expr` in pre-2024 macro definitions and suggest `expr_2021` where preserving old matching behavior is desired.

## Important APIs and Data Structures

The lint is declared as `EDITION_2024_EXPR_FRAGMENT_SPECIFIER` and grouped into the `Expr2024` early lint pass. The pass works over `rustc_ast::tokenstream::TokenStream` and `TokenTree`, using `TokenKind::Dollar`, `Ident`, `NtIdent`, and `Colon`. Emission uses `MacroExprFragment2024` from `lints.rs`.

## Control Flow

`check_mac_def` sends each macro definition body to `check_tokens`. `check_tokens` recursively walks token trees and tracks a three-token state: dollar, identifier, colon. When it sees the identifier after `$ name :`, it calls `check_ident_token`. `check_ident_token` ignores non-identifier tokens, identifiers already in the 2024 edition or later, and non-`expr` fragments. Matching pre-2024 `expr` fragments produce a lint at the fragment token span.

## Dependencies

It depends on token stream structures from `rustc_ast`, edition comparison from `rustc_span::edition::Edition`, `sym::expr`, and lint declaration helpers from `rustc_session`.

## Integration Points

The pass plugs into early lint traversal through `EarlyLintPass::check_mac_def`. Its diagnostic payload lives in `lints.rs`, and the future-incompatible metadata ties it to the Rust 2024 macro fragment edition migration.

## Risks

The state machine is intentionally simple and token-oriented; macro matcher token edge cases are the main risk. Span edition checks are important to avoid linting newly written 2024 macros. Recursive delimited traversal must not miss nested matchers.

## Test/Build Signals

Build checks validate token API usage and diagnostic payload fields. Edition UI tests should cover `$e:expr`, already-2024 spans, nested delimiters, non-`expr` fragments, and automatic suggestion behavior.
