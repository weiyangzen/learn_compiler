# Research: sources/rust-clippy/tests/ui/auxiliary/proc_macro_derive.rs

## Purpose
auxiliary crate used by neighboring UI tests to supply external items, macros, or proc-macro surfaces; directly names Clippy lints such as `field_reassign_with_default`, `eq_op`, `literal_string_with_formatting_args`, and `missing_const_for_fn`.

## Important APIs/Data Structures
functions: `derive`, `derive_std`, `fmt`, `derive_foo`, `lint`, `derive_use_self`, `new`, `mini_macro`, `needless_take_by_value`, and `needless_loop`; structs: `A`, `ExtraLifetime`, and `NonCanonicalClone`; macro invocations/definitions: `assert_eq!`, `quote!`, `write!`, `println!`, `line!`, `unimplemented!`, and `todo!`; crate/item attributes include `feature(proc_macro_quote, proc_macro_span)`, `allow(clippy::field_reassign_with_default)`, `allow(clippy::eq_op)`, `allow(clippy::literal_string_with_formatting_args)`, `proc_macro_derive(DeriveSomething)`, `allow(dead_code)`, `proc_macro_derive(ImplStructWithStdDisplay)`, and `proc_macro_derive(FieldReassignWithDefault)`.

## Control Flow
helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `proc_macro::{Delimiter, Group, Ident, Literal, Punct, Spacing, Span, TokenStream, TokenTree, quote}`; extern crates `proc_macro`, and `core`; requires nightly features declared at crate level.

## Integration Points
compiled as an auxiliary crate and consumed through `//@ aux-build` or extern-crate linkage by test crates.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; nightly feature gates or target-specific directives make the fixture sensitive to compiler and platform support; public API changes here can silently break dependent UI tests that import the auxiliary crate; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 7808 bytes across 243 lines.
