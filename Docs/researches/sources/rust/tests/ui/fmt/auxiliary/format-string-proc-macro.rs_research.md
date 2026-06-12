# Research: sources/rust/tests/ui/fmt/auxiliary/format-string-proc-macro.rs

## Purpose
This UI test targets Rust formatting machinery in `format-string-proc-macro`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: foo_with_input_span, err_with_input_span, build_format, respan_to_invalid_format_literal, capture_a_with_prepended_space_preserve_span, format_args_captures, and 2 more

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; macro expansion is part of the exercised flow

## Dependencies
extern crates proc_macro; imports proc_macro::{Delimiter, Group, Ident, Literal, Punct, Spacing, Span, TokenStream, TokenTree}, std::iter::FromIterator; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/auxiliary/format-string-proc-macro.rs`; serves as an auxiliary crate for sibling tests rather than a primary diagnostic case

## Risks
target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
standard rustc UI harness behavior applies; expected output is inferred from inline markers and companion stderr files when present
