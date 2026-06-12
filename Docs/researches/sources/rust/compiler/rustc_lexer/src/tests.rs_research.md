# Research: sources/rust/compiler/rustc_lexer/src/tests.rs

## Purpose

This file tests the raw lexer behavior in `rustc_lexer::lib`. It uses direct cursor calls and `expect-test` snapshots to verify raw-string validation, shebang stripping, token kind classification, token lengths, literal suffix offsets, comment doc styles, nested comments, lifetimes, and frontmatter handling.

## Important APIs/Data Structures

- `check_raw_str` constructs an `r...` input, advances past `r`, and asserts `Cursor::raw_double_quoted_string`.
- `check_lexing(src, frontmatter_allowed, expect)` tokenizes source and snapshot-compares the debug representation of every `Token`.
- Tests exercise `RawStrError`, `FrontmatterAllowed`, `TokenKind`, `LiteralKind`, `DocStyle`, and `strip_shebang`.
- `expect_test::{expect, Expect}` provides inline expected output.

## Control Flow

The raw-string tests cover valid naked raw strings, invalid starters, unterminated strings, too many delimiters, and cases where extra terminators are intentionally left for parser handling. The shebang test checks that leading `#!` lines are stripped unless the next non-whitespace/comment token is `[` and verifies that non-first-line shebang-like text is not stripped.

Snapshot tests call `tokenize`, format each token with `Debug`, and compare against inline expectations. They cover a normal Rust snippet, comment flavors and doc style detection, recursive block comments, char literals, lifetime classification, raw string delimiter length, literal suffix handling across string/numeric/raw forms, and frontmatter behavior when enabled versus disabled.

## Dependencies

The tests depend on the lexer module under `super::*` and on `expect-test`. They do not use rustc parser/session infrastructure, which keeps them fast and focused on raw tokenization.

## Integration Points

These tests are the closest guardrail for parser-facing token contracts. The expected `TokenKind`, `len`, and `suffix_start` values document what `rustc_parse::lexer` can rely on when converting raw tokens into richer parser tokens and diagnostics.

## Risks

- Inline snapshots are precise; legitimate token length or debug-format changes require expectation updates.
- The tests cover representative cases but not every operator, Unicode identifier, emoji, guarded-string, or malformed frontmatter recovery path.
- `check_raw_str` directly calls a private cursor method from the test module, so internal refactors can require test rewrites without public API changes.

## Test/Build Signals

The direct signal is running the lexer test suite through `cargo test -p rustc_lexer` or bootstrap's equivalent. Parser UI failures are also relevant if these snapshots are changed because downstream parser diagnostics may depend on these raw token classifications.
