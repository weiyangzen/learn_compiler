# Research: sources/rust/src/tools/clippy/tests/ui/iter_cloned_collect.rs

## Purpose
This Clippy UI test fixture exercises iter().cloned().collect() patterns replaceable by to_vec or cloning the collection. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Handle macro expansion in suggestion; Issue #3704; Issue #6808.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::useless_vec`.
- Rust lint/feature attributes also shape compilation: `unused`.
- Imports/modules used by the fixture: `use std::collections::{HashSet, VecDeque};`, `mod issue9119 { use std::iter;`.
- Local data types include `Example`.
- Implementation blocks cover `iter::FromIterator<Example> for Vec<u8>`.
- Callable entry points and helpers include `main`, `from_iter`, `foo`.
- Notable macro calls include `vec`, `assert_eq`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.
- Unsafe blocks or pointer operations are present, so the fixture also checks that diagnostics do not erase required unsafety context.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::collections::{HashSet, VecDeque}`, `mod issue9119 { std::iter`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (6 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Pointer or unsafe-code examples must preserve ownership and type-safety context while still triggering the intended lint.
- Collection iteration examples must distinguish deterministic APIs from hash-order-sensitive behavior.

## Test/Build Signals
- Source size: 62 lines, 50 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::useless_vec`.
- Inline annotations provide 6 local diagnostic expectations for stderr comparison.
