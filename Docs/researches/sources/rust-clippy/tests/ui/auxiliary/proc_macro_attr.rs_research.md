# Research: sources/rust-clippy/tests/ui/auxiliary/proc_macro_attr.rs

## Purpose
auxiliary crate used by neighboring UI tests to supply external items, macros, or proc-macro surfaces; directly names Clippy lints such as `useless_conversion`, `uninlined_format_args`, and `let_and_return`.

## Important APIs/Data Structures
functions: `dummy`, `fake_async_trait`, `rename_my_lifetimes`, `make_name`, `mut_receiver_of`, `fake_main`, `block_on`, `fake_desugar_await`, `rewrite_struct`, and `with_empty_docs`; structs: `attributes`; macro invocations/definitions: `parse_macro_input!`, `quote_spanned!`, `parse_quote!`, `quote!`, `format!`, `parse_quote_spanned!`, and `vec!`; crate/item attributes include `feature(proc_macro_hygiene, proc_macro_quote, box_patterns)`, `allow(clippy::useless_conversion, clippy::uninlined_format_args)`, `proc_macro_attribute`, `crate_type = "lib"`, `allow(clippy::let_and_return)`, `doc = #doc_comment`, and `allow(unused)`.

## Control Flow
helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; async blocks/functions are present so the fixture covers lowered future state and await-sensitive lint logic; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `proc_macro::TokenStream`, `quote::{quote, quote_spanned}`, `syn::spanned::Spanned`, `syn::token::Star`, and `syn::{
    FnArg, ImplItem, ItemFn, ItemImpl, ItemStruct, ItemTrait, Lifetime, Pat, PatIdent, PatType, Signature, TraitItem,
    Type, Visibility, parse_macro_input, parse_quote,
}`; extern crates `proc_macro`, `quote`, and `syn`; requires nightly features declared at crate level.

## Integration Points
compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; nightly feature gates or target-specific directives make the fixture sensitive to compiler and platform support; public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 6081 bytes across 190 lines.
