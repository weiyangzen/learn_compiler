# Research: sources/rust/src/tools/miri/bench-cargo-miri/range-iteration/src/main.rs

## Purpose

This tiny benchmark runs an empty `0..50_000` range loop to create interpreter work for Miri's allocation-id garbage collection paths.

## Important APIs and Data Structures

The only significant API/data structure is Rust's `Range<usize>` iterator created by `0..50_000`.

## Control Flow

`main` executes a `for _ in 0..50_000 {}` loop. The body is empty, so all runtime work comes from range iteration and interpreter bookkeeping.

## Dependencies

It depends only on standard range iteration and compiler lowering of `for` loops.

## Integration Points

The file integrates with the cargo-miri benchmark harness and gives Miri a minimal workload that isolates loop/range execution overhead.

## Risks

The empty body makes the benchmark sensitive to compiler optimization and interpreter dispatch changes. Changing the upper bound directly changes the runtime signal.

## Test and Build Signals

Signals are successful compilation and completion under `./miri bench`. The benchmark should remain side-effect free.
