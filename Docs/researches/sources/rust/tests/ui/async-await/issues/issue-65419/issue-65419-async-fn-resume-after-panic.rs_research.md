# Research: sources/rust/tests/ui/async-await/issues/issue-65419/issue-65419-async-fn-resume-after-panic.rs

## Purpose
This diagnostic UI test exercises a regression scenario for async/await lowering, diagnostics, or borrow checking in `sources/rust/tests/ui/async-await/issues/issue-65419/issue-65419-async-fn-resume-after-panic.rs`. It enables `coroutines, coroutine_trait`.

## Important APIs/Data Structures
Named items and implementation surfaces: `after`, `foo`, `main`, `block_on`, `VTABLE`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, `manual `Future::poll` or polling helpers`, `macros or macro expansion`, `generic/lifetime constraints`, `unsafe operations or unsafe attributes`, `loops and control-flow exits`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: `std::panic`, `core::{ future::Future, pin::Pin, task::{Context, Poll, RawWaker, RawWakerVTable, Waker}, }`.
Compile-test directives: `run-fail`, `needs-unwind`, `regex-error-pattern: thread 'main'.*panicked`, `error-pattern: `async fn` resumed after panicking`, `edition:2018`.

## Integration Points
This file connects to edition-specific parser or lint behavior, nightly feature gating.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 52 source lines; 4 `async` tokens; 0 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.
