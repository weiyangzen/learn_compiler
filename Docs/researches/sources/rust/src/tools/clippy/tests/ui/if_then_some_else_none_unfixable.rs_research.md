# Research: sources/rust/src/tools/clippy/tests/ui/if_then_some_else_none_unfixable.rs

## Purpose
This Clippy UI test fixture exercises Option-producing if expressions equivalent to bool::then. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. The `unfixable` variant is especially about keeping suggestions conservative when spans, macro expansion, comments, or formatting make an automatic fix unsafe.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::if_then_some_else_none`, `clippy::manual_is_multiple_of`.
- Imports/modules used by the fixture: `mod issue15257 { use std::pin::Pin;`, `use std::ops::Rem;`.
- Local data types include `Foo`, `Bar`.
- Implementation blocks cover `Bar for Foo`.
- Callable entry points and helpers include `pointer_unsized_coercion`, `reborrow_as_pin`, `do_something`.
- Notable macro calls include `todo`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- The fixture is organized around helper functions rather than runtime behavior; compiling the function bodies is enough to exercise the lint.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.
- Conditional branches are used to compare linted and non-linted control-flow shapes.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `mod issue15257 { std::pin::Pin`, `std::ops::Rem`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (2 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- A major risk is accidentally upgrading a suggestion to machine-applicable when the fixture is meant to prove it should remain unfixable.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 35 lines, 29 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::if_then_some_else_none`, `clippy::manual_is_multiple_of`.
- Inline annotations provide 2 local diagnostic expectations for stderr comparison.
