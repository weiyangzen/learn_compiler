# Research: sources/rust-clippy/tests/ui/auxiliary/proc_macro_suspicious_else_formatting.rs

## Purpose
auxiliary crate used by neighboring UI tests to supply external items, macros, or proc-macro surfaces; its path and item names target the `auxiliary` scenario.

## Important APIs/Data Structures
functions: `read_ident`, and `derive_bad_span`; macro invocations/definitions: `panic!`, and `assert_eq!`; crate/item attributes include `proc_macro_derive(DeriveBadSpan)`.

## Control Flow
helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `proc_macro::{Delimiter, Group, Ident, Span, TokenStream, TokenTree, token_stream}`; extern crates `proc_macro`.

## Integration Points
compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 2829 bytes across 69 lines.
