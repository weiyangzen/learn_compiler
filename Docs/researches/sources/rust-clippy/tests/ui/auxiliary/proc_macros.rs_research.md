# Research: sources/rust-clippy/tests/ui/auxiliary/proc_macros.rs

## Purpose
auxiliary crate used by neighboring UI tests to supply external items, macros, or proc-macro surfaces; directly names Clippy lints such as `needless_ifs`.

## Important APIs/Data Structures
functions: `make_error`, `expect_tt`, `punct_with_span`, `group_with_span`, `with_span`, `external`, `write_with_span`, `make_it_big`, `inline_macros`, and `new`; structs: `LookaheadIter`, `MacWriter`, `MacroArm`, and `Expander`; macro invocations/definitions: `compile_error!`, `format!`, `parse_macro_input!`, `parse_quote_spanned!`, `quote!`, and `inline!`; crate/item attributes include `feature(proc_macro_span)`, `allow(clippy::needless_ifs, dead_code)`, `proc_macro`, `proc_macro_attribute`, and `derive(Default)`.

## Control Flow
helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `core::mem`, `proc_macro::Delimiter::{self, Brace, Parenthesis}`, `proc_macro::Spacing::{self, Alone, Joint}`, `proc_macro::token_stream::IntoIter`, `proc_macro::{Group, Ident, Literal, Punct, Span, TokenStream, TokenTree as TT}`, and `syn::spanned::Spanned`; extern crates `proc_macro`; requires nightly features declared at crate level.

## Integration Points
compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; nightly feature gates or target-specific directives make the fixture sensitive to compiler and platform support; public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 18227 bytes across 489 lines.
