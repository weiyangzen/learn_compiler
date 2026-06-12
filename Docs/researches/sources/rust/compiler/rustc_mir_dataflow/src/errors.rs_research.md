# Research: sources/rust/compiler/rustc_mir_dataflow/src/errors.rs

## Purpose

`errors.rs` defines diagnostic structs emitted by MIR dataflow sanity checks and stop-after-dataflow test hooks.

## Important APIs and Data Structures

- `StopAfterDataFlowEndedCompilation` emits the fatal stop marker.
- `PeekMustBePlaceOrRefPlace`, `PeekMustBeNotTemporary`, `PeekBitNotSet`, `PeekArgumentNotALocal`, and `PeekArgumentUntracked` wrap `Span` fields for `rustc_peek` validation errors.
- Each type derives `Diagnostic` and names a diagnostic message with `#[diag(...)]`.

## Control Flow

This file contains no runtime control flow beyond diagnostic construction by callers. `rustc_peek.rs` creates these structs when it encounters malformed `rustc_peek` calls, untracked places, unset dataflow bits, non-local liveness peeks, or a requested stop after dataflow.

## Dependencies

The file depends on `rustc_macros::Diagnostic` and `rustc_span::Span`.

## Integration Points

The diagnostics are used by `rustc_peek.rs`, and their keys must line up with rustc diagnostic infrastructure. They are private to the crate with `pub(crate)` visibility.

## Risks

Renaming diagnostics or changing span annotations can break UI test expectations. Because these are compiler diagnostics, message stability and precise primary spans matter more than local logic.

## Test and Build Signals

UI tests using `#[rustc_mir]` and `rustc_peek` should show expected error text and spans. Compiler build checks catch malformed diagnostic derives or missing translation keys in the surrounding diagnostic system.
