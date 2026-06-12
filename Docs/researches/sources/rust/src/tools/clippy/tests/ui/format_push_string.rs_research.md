# Research: sources/rust/src/tools/clippy/tests/ui/format_push_string.rs

## Purpose
This Clippy UI test fixture exercises using format! solely to append to an existing String. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: TODO: recognize the already imported `fmt::Write`, and don't add a note suggesting to import it; again.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::format_push_string`.
- Imports/modules used by the fixture: `use std::fmt::Write;`, `mod import_write { mod push_str { mod imported_anonymously { fn main(string: &mut String) { use std::fmt::Write as _;`, `mod imported { fn main(string: &mut String) { use std::fmt::Write;`, `mod imported_anonymously_in_module { use std::fmt::Write as _;`, `mod imported_in_module { use std::fmt::Write;`, `mod imported_and_imported { fn foo(string: &mut String) { use std::fmt::Write;`, `mod add_assign { mod imported_anonymously { fn main(string: &mut String) { use std::fmt::Write as _;`.
- Callable entry points and helpers include `main`, `foo`, `bar`.
- Notable macro calls include `format`, `macro_rules`, `string`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::fmt::Write`, `mod import_write { mod push_str { mod imported_anonymously { fn main(string: &mut String) { std::fmt::Write as _`, `mod imported { fn main(string: &mut String) { std::fmt::Write`, `mod imported_anonymously_in_module { std::fmt::Write as _`, `mod imported_in_module { std::fmt::Write`, `mod imported_and_imported { fn foo(string: &mut String) { std::fmt::Write`, `mod add_assign { mod imported_anonymously { fn main(string: &mut String) { std::fmt::Write as _`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (15 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 132 lines, 104 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::format_push_string`.
- Inline annotations provide 15 local diagnostic expectations for stderr comparison.
