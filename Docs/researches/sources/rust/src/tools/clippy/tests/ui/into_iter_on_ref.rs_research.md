# Research: sources/rust/src/tools/clippy/tests/ui/into_iter_on_ref.rs

## Purpose
This Clippy UI test fixture exercises calling into_iter on references where iter/iter_mut is clearer. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::useless_vec`, `clippy::needless_borrow`, `clippy::into_iter_on_ref`.
- Imports/modules used by the fixture: `use std::collections::*;`.
- Local data types include `X`.
- Callable entry points and helpers include `main`.
- Notable macro calls include `vec`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::collections::*`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (26 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.
- Collection iteration examples must distinguish deterministic APIs from hash-order-sensitive behavior.

## Test/Build Signals
- Source size: 69 lines, 62 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::useless_vec`, `clippy::needless_borrow`, `clippy::into_iter_on_ref`.
- Inline annotations provide 26 local diagnostic expectations for stderr comparison.
