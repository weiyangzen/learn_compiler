# Research: sources/rust/library/std/src/macros/tests.rs

## Purpose
This file contains regression tests for `dbg!` macro temporary lifetime behavior. The tests ensure `dbg!` does not drop user temporaries too early and does not leak internal temporaries past the macro invocation.

## Important APIs and Data Structures
- Imports `core::fmt::Debug` for local debug-derived test types.
- `no_dropping_temps` calls `dbg!` on references to temporary values and tuple-style invocations.
- `no_leaking_internal_temps_from_dbg` defines borrowing `Bar<'a>` and checks drop order around `dbg!(bar)`.
- `no_leaking_internal_temps_from_dbg_even_on_false_unwind` uses `super let` to emulate problematic tail-expression drop order and false unwind paths.

## Control Flow
The tests are primarily compile-time borrow/drop-order checks. If `dbg!` creates an internal temporary with an overly long lifetime, borrow checking or drop checking fails. Runtime assertions are minimal; the tests pass by compiling and running without premature drops or borrowck errors.

## Dependencies
The file depends on the local `dbg!` macro implementation in `macros.rs`, the `super_let` feature enabled for test builds in `lib.rs`, `Debug` derives, and `Drop` implementations used to make destructor ordering observable to the compiler.

## Integration Points
These tests directly protect the macro expansion shape used by downstream crates. They are tied to reported Rust issues about `dbg!` temporary handling and guard against changes in `macros.rs` that would alter the match-based expansion.

## Risks
- The tests rely on compile-time lifetime behavior and can be invalidated by language drop-order changes.
- The `super let` case is intentionally unusual and exists to catch false-unwind borrowck regressions.
- If `dbg!` is refactored to avoid `match`, these tests are likely to catch subtle temporary leaks.

## Test/Build Signals
The file is built only in `#[cfg(test)]` through `mod tests` in `macros.rs`. Passing signal is successful compilation and execution of the three regression tests under standard library test configuration.
