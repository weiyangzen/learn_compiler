# Research: sources/rust/library/compiler-builtins/libm-test/src/generate.rs

## Purpose

This module is the top-level generator namespace for random and systematic test-case creation.

## Important APIs/Data Structures

It reexports submodules `case_list`, `edge_cases`, `random`, and `spaced`. Utility APIs are `KnownSize<I>`, `product2`, and `product3`.

## Control Flow

`KnownSize` wraps an iterator with an expected total, increments a counter on each item, reports exact remaining size hints, and asserts the final count when exhausted. `product2` and `product3` build Cartesian-product iterators for two or three copyable iterator streams.

## Dependencies

Dependencies are only the standard iterator traits and the local generator submodules.

## Integration Points

Submodules and benchmarks use these helpers to produce exact-size test streams for progress reporting, validation, and benchmark setup.

## Risks

If the declared `KnownSize` total is wrong, the assertion fires only after full exhaustion. `product2` and `product3` require cloneable later iterators and copyable items, limiting use with owned non-copy data.

## Test/Build Signals

Signals are generator tests and benchmarks that rely on exact size hints and complete iteration without assertion failures.
