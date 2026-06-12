# Research: sources/rust/src/tools/clippy/tests/ui/from_iter_instead_of_collect.rs

## Purpose
This Clippy UI test fixture exercises direct FromIterator construction where collect is idiomatic. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::from_iter_instead_of_collect`, `clippy::useless_vec`, `clippy::manual_repeat_n`.
- Rust lint/feature attributes also shape compilation: `unused_imports`.
- Imports/modules used by the fixture: `use std::collections::{BTreeMap, BTreeSet, HashMap, VecDeque};`, `use std::collections;`.
- Local data types include `Foo`, `S`.
- Implementation blocks cover `FromIterator<bool> for Foo`, `FromIterator<&'a bool> for Foo`, `Iterator<Item = &'static i32> + Copy)`, `FromIterator<&'l T> for S<'l, T, A, B>`.
- Callable entry points and helpers include `from_iter`, `main`, `issue14581`, `test_implicit_generic_args`.
- Notable macro calls include `vec`, `todo`, `assert_eq`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::collections::{BTreeMap, BTreeSet, HashMap, VecDeque}`, `std::collections`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (24 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Collection iteration examples must distinguish deterministic APIs from hash-order-sensitive behavior.

## Test/Build Signals
- Source size: 118 lines, 93 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::from_iter_instead_of_collect`, `clippy::useless_vec`, `clippy::manual_repeat_n`.
- Inline annotations provide 24 local diagnostic expectations for stderr comparison.
