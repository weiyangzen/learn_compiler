# Research: sources/rust/src/tools/clippy/tests/ui/infinite_iter.rs

## Purpose
This Clippy UI test fixture exercises iterator adapters and consumers that can produce nontermination. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: infinite iter; infinite iter; infinite iter.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::double_ended_iterator_last`, `clippy::maybe_infinite_iter`, `clippy::infinite_iter`.
- Imports/modules used by the fixture: `use std::iter::repeat;`, `mod finite_collect { use std::collections::HashSet;`.
- Local data types include `C`.
- Implementation blocks cover `FromIterator<i32> for C`.
- Callable entry points and helpers include `square_is_lower_64`, `infinite_iters`, `potential_infinite_iters`, `main`, `from_iter`, `check_collect`.
- Notable macro calls include `println`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::iter::repeat`, `mod finite_collect { std::collections::HashSet`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (14 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Collection iteration examples must distinguish deterministic APIs from hash-order-sensitive behavior.

## Test/Build Signals
- Source size: 110 lines, 91 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::double_ended_iterator_last`, `clippy::maybe_infinite_iter`, `clippy::infinite_iter`.
- Inline annotations provide 14 local diagnostic expectations for stderr comparison.
