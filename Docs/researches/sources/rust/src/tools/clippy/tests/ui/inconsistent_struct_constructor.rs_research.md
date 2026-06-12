# Research: sources/rust/src/tools/clippy/tests/ui/inconsistent_struct_constructor.rs

## Purpose
This Clippy UI test fixture exercises constructor field ordering inconsistent with struct definitions. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Should lint.; Should NOT lint.; issue #7069..

## Important APIs/Data Structures
- Clippy lint gates: `clippy::inconsistent_struct_constructor`, `clippy::redundant_field_names`, `clippy::unnecessary_operation`, `clippy::no_effect`.
- Rust lint/feature attributes also shape compilation: `dead_code`.
- Imports/modules used by the fixture: `extern crate proc_macros;`, `mod without_base { use super::Foo;`, `mod with_base { use super::Foo;`, `mod with_allow_ty_def { use super::Bar;`.
- Local data types include `Foo`, `Bar`.
- Callable entry points and helpers include `test`, `main`.
- Notable macro calls include `inline`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `extern crate proc_macros`, `mod without_base { super::Foo`, `mod with_base { super::Foo`, `mod with_allow_ty_def { super::Bar`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (2 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 100 lines, 81 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::inconsistent_struct_constructor`, `clippy::redundant_field_names`, `clippy::unnecessary_operation`, `clippy::no_effect`.
- Inline annotations provide 2 local diagnostic expectations for stderr comparison.
