# Research: sources/rust/src/tools/clippy/tests/ui/format_args.rs

## Purpose
This Clippy UI test fixture exercises format_args!-family simplifications that can be machine-applicable. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: here be dragons, do not enter (or lint); https://github.com/rust-lang/rust-clippy/issues/7903; negative tests.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::to_string_in_format_args`, `clippy::assertions_on_constants`, `clippy::double_parens`, `clippy::eq_op`, `clippy::print_literal`, `clippy::uninlined_format_args`, `clippy::to_string_trait_impl`.
- Rust lint/feature attributes also shape compilation: `unused`, `dead_code`.
- Imports/modules used by the fixture: `use std::io::{Write, stdout};`, `use std::ops::Deref;`, `use std::panic::Location;`, `mod issue_8855 { #![allow(dead_code)] struct A {} impl std::fmt::Display for A { fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result { write!(f, "test") } } fn main() { let a = A {};`, `mod issue_9256 { #![allow(dead_code)] fn print_substring(original: &str) { assert!(original.len() > 10);`, `mod issue14952 { use std::path::Path;`.
- Local data types include `Somewhere`, `X`, `Y`, `Z`, `A`, `Foo`.
- Implementation blocks cover `ToString for Somewhere`, `Deref for X`, `Deref for Y<'a>`, `Deref for Z`, `std::fmt::Display for Z`, `std::fmt::Display for A`, `std::fmt::Debug for Foo`.
- Callable entry points and helpers include `to_string`, `deref`, `fmt`, `main`, `issue8643`, `print_substring`.
- Notable macro calls include `println`, `format`, `write`, `print`, `macro_rules`, `assert`, `my_other_macro`, `dbg`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::io::{Write, stdout}`, `std::ops::Deref`, `std::panic::Location`, `mod issue_8855 { #![allow(dead_code)] struct A {} impl std::fmt::Display for A { fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result { write!(f, "test") } } fn main() { let a = A {}`, `mod issue_9256 { #![allow(dead_code)] fn print_substring(original: &str) { assert!(original.len() > 10)`, `mod issue14952 { std::path::Path`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (26 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 204 lines, 175 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::to_string_in_format_args`, `clippy::assertions_on_constants`, `clippy::double_parens`, `clippy::eq_op`, `clippy::print_literal`, `clippy::uninlined_format_args`, `clippy::to_string_trait_impl`.
- Inline annotations provide 26 local diagnostic expectations for stderr comparison.
