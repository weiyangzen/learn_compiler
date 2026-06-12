# Research: sources/rust/src/tools/miri/tests/pass/stacked_borrows/coroutine-self-referential.rs

## Purpose
This Stacked Borrows pass test checks a coroutine pattern that keeps self-referential state across yields.

## Important APIs/data structures
Important APIs are `Coroutine`, `CoroutineState`, `Pin`, and the `firstn` coroutine that yields borrowed or internally retained values. File-local definitions include `firstn`, `move`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `firstn`, `move`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::ops::{Coroutine, CoroutineState};`, `use std::pin::Pin;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `#![feature(coroutines, coroutine_trait, stmt_expr_attributes)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
