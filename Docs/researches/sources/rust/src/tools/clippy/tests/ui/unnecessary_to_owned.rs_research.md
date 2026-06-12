# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_to_owned.rs

## Purpose
Clippy UI regression fixture for `manual_async_fn` with supporting coverage for `needless_borrow`, `needless_borrows_for_generic_args`, `needless_lifetimes`. The file is 692 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `manual_async_fn`, `needless_borrow`, `needless_borrows_for_generic_args`, `needless_lifetimes`, `owned_cow`, `ptr_arg`, `uninlined_format_args`, `unnecessary_to_owned`, `redundant_clone`, `to_string_trait_impl`, and 2 more.
- Crate attributes/directives include: `warn(clippy::unnecessary_to_owned, clippy::redundant_clone)`.
- Functions: `deref`, `as_ref`, `to_string`, `join`, `main`, `require_c_str`, `require_os_str`, `require_path`, `require_str`, `require_slice`, `require_x`, `require_deref_c_str`, and 58 more.
- Types and traits: `X`, `Opaque`, `Y`, `View`, `RenderWindow`, `Bytes`, `S1`, `S2`, `Key`, `Iri`, `Foo`, `FileType`, and 2 more.
- Modules/macros: `issue_8507`, `issue_8759`, `issue_8759_variant`, `issue_9317`, `issue_9351`, `issue_9504`, `issue_9771a`, `issue_9771b`, `issue_10021`, `issue_10033`, `issue_11952`, `issue_14242`, and 2 more.
- Method-call surface under test includes: `as_bytes`, `as_str`, `to_string`, `clone`, `push_str`, `as_ref`, `unwrap`, `into_owned`, `to_owned`, `to_os_string`, `to_path_buf`, `to_vec`, and 12 more.
- Macro-call surface includes: `vec`, `macro_rules`, `arg_from_macro`, `string_from_utf8_from_macro`, `unimplemented`, `println`, `write`, `lint`, `format`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `deref`, `as_ref`, `to_string`, `join`, `require_c_str`, and 64 more isolate individual cases; modules `issue_8507`, `issue_8759`, `issue_8759_variant`, `issue_9317`, `issue_9351`, and 7 more group issue regressions or special environments; macros `arg_from_macro`, `string_from_utf8_from_macro` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::borrow::Cow`
- `std::ffi::{CStr, CString, OsStr, OsString}`
- `std::ops::Deref`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- Broad fixture coverage means small source edits can affect many expected diagnostic spans.

## Test/build signals
- Expected diagnostics are encoded with 83 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
