# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/src/tests/mod.rs

## Purpose

Contains the main proc-macro-srv unit test suite, exercising fixture macro expansion, token cloning, literal/identifier handling, span behavior, attribute macros, malformed input, macro listing, and callback-backed line/column queries.

## Important APIs and Data Structures

The file imports helpers from `tests/utils.rs` and defines tests such as `test_derive_empty`, `test_derive_reemit_helpers`, `test_derive_error`, `test_fn_like_macro_noop`, clone/raw-ident/literal tests, span join/span ops tests, `test_attr_macro`, malformed delimiter/token tests, `list_test_macros`, and `test_fn_like_span_line_column`.

## Control Flow

Each expansion test builds input token streams, expands a named fixture macro through the dylib expander, and compares debug-formatted input/attribute/output streams for both `SpanId` and full rust-analyzer spans. Malformed input tests assert parser panics, and listing tests compare the fixture macro inventory.

## Dependencies

Depends on `expect-test` snapshots and helper functions/macros from `tests/utils.rs`, which in turn depend on the fixture dylib and server APIs.

## Integration Points

These tests are the primary behavioral contract for `dylib`, token_stream parsing/printing, server span backends, and proc-macro fixture expectations.

## Risks

Snapshot expectations are large and sensitive to formatting, span rendering, lexer behavior, and rustc proc_macro output. Some malformed-input tests assert panic messages exactly, which can change when parser diagnostics change.

## Test and Build Signals

Run with `cargo test -p proc-macro-srv --features sysroot-abi`. Fixture availability requires nightly/bootstrap support through `proc-macro-test`.
