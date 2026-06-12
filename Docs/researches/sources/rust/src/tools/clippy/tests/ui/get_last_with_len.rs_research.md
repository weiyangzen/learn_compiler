# Research: sources/rust/src/tools/clippy/tests/ui/get_last_with_len.rs

## Purpose
This Clippy UI test fixture exercises last-element access through len arithmetic. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::get_last_with_len`, `clippy::useless_vec`.
- Rust lint/feature attributes also shape compilation: `unused`.
- Imports/modules used by the fixture: `use std::collections::VecDeque;`.
- Local data types include `S`.
- Callable entry points and helpers include `dont_use_last`, `indexing_two_from_end`, `index_into_last`, `use_last_with_different_vec_length`, `in_field`, `main`.
- Notable macro calls include `vec`, which are part of the syntactic surface the UI test feeds to Clippy.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::collections::VecDeque`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (6 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.
- Macro expansion and hygiene can hide the original span, so diagnostics must avoid suggesting edits in generated or ambiguous code.

## Test/Build Signals
- Source size: 53 lines, 42 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::get_last_with_len`, `clippy::useless_vec`.
- Inline annotations provide 6 local diagnostic expectations for stderr comparison.
