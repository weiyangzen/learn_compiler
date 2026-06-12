# Research: sources/rust/library/coretests/tests/future.rs

## Purpose
This file tests `std::future::join!` and basic future polling semantics in the coretests crate. It verifies output tuple construction, pending wakeups, argument evaluation behavior, temporary lifetimes, try-flow behavior, and auto-trait properties for `Pending<T>`.

## Important APIs/Data Structures
`PollN` is a small `Future` implementation that returns `Pending` until it has been polled a configured number of times. The tests use `Future`, `Pin`, `Context`, `Poll`, `Wake`, `Arc`, `thread::park`, `thread::unpark`, and the `join!` macro.

## Control Flow
`test_join` runs an async block through a local `block_on`, then awaits joins with one, several, and differently delayed futures. A nested module contains compile-oriented tests for function-like argument semantics and runtime tests for `?` propagation and temporary borrowing. `block_on` loops until the pinned future returns `Ready`, parking between wakeups.

## Dependencies
The file depends on `std` task and threading support and on the unstable `future_join` feature enabled by the crate root.

## Integration Points
It integrates with the crate root `future` module and protects macro expansion semantics for `join!`, especially evaluation order and borrow behavior at call sites.

## Risks
Regressions can appear as unnecessary moves, incorrect tuple output, lost wakeups, temporary lifetime mishandling, or changed auto-trait bounds.

## Test/Build Signals
Runtime success confirms the minimal executor observes wakeups correctly. Compile-only helper functions signal whether trait bounds and borrow semantics remain accepted by the compiler.
