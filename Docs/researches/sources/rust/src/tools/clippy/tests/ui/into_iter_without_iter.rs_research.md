# Research: sources/rust/src/tools/clippy/tests/ui/into_iter_without_iter.rs

## Purpose
This Clippy UI test fixture exercises types offering IntoIterator without ordinary iter helpers. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Both iter and iter_mut methods exist, don't lint; Only `iter` exists, no `iter_mut`; `iter` exists, but `IntoIterator` is implemented for an alias. inherent_impls doesn't "normalize".

## Important APIs/Data Structures
- Clippy lint gates: `clippy::into_iter_without_iter`.
- Imports/modules used by the fixture: `extern crate proc_macros;`, `use std::iter::IntoIterator;`, `use std::ops::Deref;`.
- Local data types include `S1`, `S2`, `S3`, `S4`, `S5`, `Issue12037`, `ImplWithForeignSpan`, `Allowed`, `Thing`, `Thing2`.
- Implementation blocks cover `IntoIterator for &'a S1`, `IntoIterator for &'a mut S1`, `IntoIterator for &'a S2<T>`, `IntoIterator for &'a mut S2<T>`, `S3<'a, T>`, `IntoIterator for &S3<'a, T>`, `IntoIterator for &mut S3<'a, T>`, `S4<'a, T>`, `IntoIterator for &S4<'a, T>`, `IntoIterator for &mut S4<'a, T>`.
- Callable entry points and helpers include `into_iter`, `iter`, `iter_mut`, `main`, `deref`, `next`.
- Notable macro calls include `todo`, `macro_rules`, `generate_impl`, `external`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Macro definitions or macro calls are part of the flow, so span provenance and expansion hygiene matter.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `extern crate proc_macros`, `std::iter::IntoIterator`, `std::ops::Deref`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (6 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 227 lines, 194 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::into_iter_without_iter`.
- Inline annotations provide 6 local diagnostic expectations for stderr comparison.
