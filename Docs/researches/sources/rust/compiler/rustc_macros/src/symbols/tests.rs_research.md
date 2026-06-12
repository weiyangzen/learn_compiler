# Research: sources/rust/compiler/rustc_macros/src/symbols/tests.rs

## Purpose

This test module exercises the `symbols!` proc-macro implementation as ordinary unit tests. It is intended for interactive development of symbol table generation.

## Important APIs/data structures

`test_symbols` includes `rustc_span/src/symbol.rs`, parses it as a `syn::File`, locates the `symbols!` macro invocation, and passes its token body to `test_symbols_macro`.

`test_symbols_macro` calls `symbols_with_errors`, verifies the output parses as a Rust file, and compares emitted error strings. Additional tests construct duplicate keyword/symbol inputs with `quote!`.

## Control flow

The real-symbol test expects one error because `proc_macro::tracked_env` is unavailable in unit tests. Duplicate tests validate duplicate detection within keywords, within symbols, and across keyword/symbol sections.

## Dependencies

The tests depend on the parent module's private `symbols_with_errors`, `proc_macro2::TokenStream`, `quote`, and `syn` parsing. They also depend on the relative path to `rustc_span/src/symbol.rs`.

## Integration points

These tests provide local feedback for a macro that normally runs as part of `rustc_span`. They check generated syntax without needing the full compiler expansion path.

## Risks

The tests compare exact diagnostic strings, so intentional wording changes need test updates. The real-symbol test depends on a stable relative source layout. It cannot test successful tracked environment handling because proc-macro APIs are not available in this unit-test context.

## Test/build signals

Run from `compiler/rustc_macros` with `cargo test symbols::test_symbols -- --nocapture` for the real invocation, or broader `cargo test -p rustc_macros symbols` for all symbol macro tests.
