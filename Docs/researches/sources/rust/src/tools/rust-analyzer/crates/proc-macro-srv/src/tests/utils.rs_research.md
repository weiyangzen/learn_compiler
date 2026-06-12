# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/src/tests/utils.rs

## Purpose

Provides helper functions and a mock client callback for proc-macro-srv tests.

## Important APIs and Data Structures

Important functions are `parse_string`, `parse_string_spanned`, `assert_expand`, `assert_expand_attr`, private `assert_expand_impl`, `list`, and `assert_expand_with_callback`. `MockCallback` implements `ProcMacroClientInterface` for source text, line/column, byte ranges, and basic span passthrough.

## Control Flow

`assert_expand_impl` loads the fixture dylib, parses input for both `SpanId` and full `Span` modes, expands the named macro, and compares formatted streams to supplied expectations. `assert_expand_with_callback` runs a spanned expansion with a callback that computes line/column from `line_index` over the fixture text.

## Dependencies

Depends on `expect-test`, `span`, `line-index`, `temp_dir`, and server internals including `EnvSnapshot`, `ProcMacroSrv`, `SpanId`, `dylib::Expander`, `TokenStream`, and `proc_macro_test_dylib_path`.

## Integration Points

This helper layer keeps `tests/mod.rs` focused on expected behavior while centralizing dylib loading, parsing, and span fixture construction.

## Risks

Helpers use `unwrap` heavily, intentionally failing tests on parse/load/expand errors. The callback is partial and returns empty/default values for file paths and parent spans, so it only validates APIs needed by current tests.

## Test and Build Signals

Signals are all proc-macro-srv tests that call these helpers, especially expansion snapshots and the line/column callback test.
