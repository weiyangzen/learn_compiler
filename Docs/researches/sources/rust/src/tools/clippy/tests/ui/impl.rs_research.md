# Research: sources/rust/src/tools/clippy/tests/ui/impl.rs

## Purpose
This Clippy UI test fixture exercises implementation block style and associated item lint coverage. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: issue #5772; Ok, the struct is allowed to have multiple impls.; Ok, the first block is skipped by this lint..

## Important APIs/Data Structures
- Clippy lint gates: `clippy::extra_unused_lifetimes`, `clippy::multiple_inherent_impl`.
- Rust lint/feature attributes also shape compilation: `dead_code`.
- Imports/modules used by the fixture: `mod submod { struct MyStruct;`, `use std::fmt;`, `use std::fmt::Debug;`.
- Local data types include `MyStruct`, `WithArgs`, `is`, `Allowed`, `AllowedImpl`, `OneAllowedImpl`, `ExpectedFulfilled`, `OneExpected`, `Lifetime`, `Generic`.
- Implementation blocks cover `MyStruct`, `super::MyStruct`, `fmt::Debug for MyStruct`, `WithArgs<u32>`, `WithArgs<u64>`, `Allowed`, `AllowedImpl`, `OneAllowedImpl`, `ExpectedFulfilled`, `OneExpected`.
- Callable entry points and helpers include `first`, `second`, `lifetimed`, `other`, `third`, `fmt`, `f1`, `f2`, `f3`, `make_one`.
- Notable macro calls include `todo`, `write`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `mod submod { struct MyStruct`, `std::fmt`, `std::fmt::Debug`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (10 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 145 lines, 112 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::extra_unused_lifetimes`, `clippy::multiple_inherent_impl`.
- Inline annotations provide 10 local diagnostic expectations for stderr comparison.
