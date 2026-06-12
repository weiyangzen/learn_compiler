# Research: sources/rust/compiler/rustc_builtin_macros/src/format_foreign/shell/tests.rs

## Purpose
This file tests shell-style foreign-format detection for formatting diagnostics. It verifies parsing and translation of `$0`-style ordinal references, `$NAME`-style identifier references, and `$$` escapes.

## Important APIs/data structures
The tests import `Substitution` and private `parse_next_substitution` from the parent `shell` module, plus `iter_subs` in the iterator test. The helper macro `assert_eq_pnsat!` compares parser translation results against expected Rust placeholder strings.

## Control flow
`test_escape` checks no-match and `$$` cases. `test_parse` asserts exact substitution variants and byte positions for one-character ordinals and ASCII names. `test_iter` checks scanning mixed text with ordinal, escape, named, and invalid `$!` input. `test_translation` checks resulting `{0}`, `{9}`, `{stuff}`, and partial handling of `$10`, which parses as `$1`.

## Dependencies
The file depends only on the parent `shell` module implementation. It does not use `ExtCtxt`, rustc parser state, or UI diagnostic machinery.

## Integration points
These tests guard the suggestion source used by `format.rs` after printf detection fails. They ensure shell-like placeholders are translated into Rust named or positional format placeholders before being offered in compiler diagnostics.

## Risks
Shell syntax is broader than this heuristic. The parser only supports one-digit ordinal references and simple ASCII identifiers, so tests should continue to reflect deliberate limited support rather than full shell expansion.

## Test/build signals
The primary signal is the module unit-test suite. Integration coverage comes from format macro UI tests that trigger shell-style suggestion diagnostics.
