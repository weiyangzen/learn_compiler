# Research: sources/rust/src/tools/clippy/tests/ui/format_push_string_unfixable.rs

## Purpose
This Clippy UI test fixture exercises using format! solely to append to an existing String. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. The `unfixable` variant is especially about keeping suggestions conservative when spans, macro expansion, comments, or formatting make an automatic fix unsafe. Source comments/directives highlight cases such as: if let; match; TODO: suggest importing `std::fmt::Write`;.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::format_push_string`.
- Imports/modules used by the fixture: `mod issue9493 { pub fn u8vec_to_hex(vector: &Vec<u8>, upper: bool) -> String { let mut hex = String::with_capacity(vector.len() * 2);`, `mod import_write { mod push_str { // TODO: suggest importing `std::fmt::Write`;`, `mod not_imported { fn main(string: &mut String) { string.push_str(&format!("{:?}", 1234));`, `mod not_imported_and_not_imported { fn foo(string: &mut String) { string.push_str(&format!("{:?}", 1234));`, `mod not_imported_and_imported { fn foo(string: &mut String) { string.push_str(&format!("{:?}", 1234));`, `use std::fmt::Write;`, `mod imported_and_not_imported { fn foo(string: &mut String) { use std::fmt::Write;`, `mod add_assign { // TODO: suggest importing `std::fmt::Write`;`.
- Callable entry points and helpers include `u8vec_to_hex`, `other_cases`, `main`, `foo`, `bar`.
- Notable macro calls include `format`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.
- Conditional branches are used to compare linted and non-linted control-flow shapes.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `mod issue9493 { pub fn u8vec_to_hex(vector: &Vec<u8>, upper: bool) -> String { let mut hex = String::with_capacity(vector.len() * 2)`, `mod import_write { mod push_str { // TODO: suggest importing `std::fmt::Write``, `mod not_imported { fn main(string: &mut String) { string.push_str(&format!("{:?}", 1234))`, `mod not_imported_and_not_imported { fn foo(string: &mut String) { string.push_str(&format!("{:?}", 1234))`, `mod not_imported_and_imported { fn foo(string: &mut String) { string.push_str(&format!("{:?}", 1234))`, `std::fmt::Write`, `mod imported_and_not_imported { fn foo(string: &mut String) { std::fmt::Write`, `mod add_assign { // TODO: suggest importing `std::fmt::Write``.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (17 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- A major risk is accidentally upgrading a suggestion to machine-applicable when the fixture is meant to prove it should remain unfixable.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 144 lines, 123 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::format_push_string`.
- Inline annotations provide 17 local diagnostic expectations for stderr comparison.
