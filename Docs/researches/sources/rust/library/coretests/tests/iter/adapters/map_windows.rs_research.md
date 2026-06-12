# Research: sources/rust/library/coretests/tests/iter/adapters/map_windows.rs

## Purpose
This file tests the unstable `Iterator::map_windows` adapter. It verifies sliding window output, drop safety, panic safety, exact window sizes, zero-sized types, laziness, size hints, and behavior over unfused iterators.

## Important APIs/Data Structures
The tests use `map_windows`, fixed-size array references, atomic counters, drop-counting helper types, panic-producing iterators, and custom iterators with explicit `size_hint` behavior.

## Control Flow
Helper functions build inputs and expected window outputs. Drop tests track how many buffered elements are released. Panic tests force failures at different stages to verify buffered state is cleaned up. Size and laziness tests consume partial outputs and inspect observed side effects.

## Dependencies
The file depends on `std::sync::atomic`, panic behavior, and the crate's `iter_map_windows` feature.

## Integration Points
It is loaded by `iter/adapters/mod.rs` and tests one of the more stateful iterator adapters because it owns an internal rolling buffer.

## Risks
Main risks are unsound buffer initialization, double-drop or leak on panic, incorrect zero-sized-type handling, off-by-one window emission, and inaccurate size hints.

## Test/Build Signals
Passing tests give strong confidence that `map_windows` handles normal, edge, and unwinding paths safely.
