# Research: sources/rust/library/coretests/tests/iter/adapters/zip.rs

## Purpose
This file tests `Iterator::zip` under forward, reverse, side-effecting, nested, trusted-random-access, panic-safety, and historical regression scenarios.

## Important APIs/Data Structures
The tests use `zip`, `nth`, `nth_back`, `next_back`, `map`, `cloned`, `rev`, `TrustedRandomAccess`, `catch_unwind`, atomics, `Cell`, and custom iterators.

## Control Flow
Tests pair iterators of equal and unequal lengths, consume through nth and reverse paths, and record side effects to ensure only required elements are touched. Panic-safety tests trigger unwinding inside nested zips. Regression tests cover overflow-sized zips and stateful cell behavior from past issues.

## Dependencies
The file depends on `core::iter::*`, parent helpers, panic handling, atomics, and `Cell`.

## Integration Points
It is included by `iter/adapters/mod.rs` and protects one of the most important iterator-composition adapters, including specialization-sensitive paths.

## Risks
Risks include over-consuming either side, incorrect reverse alignment, unsound trusted-random-access composition, leaks or double drops during panic, and overflow when sizes exceed addressable collection lengths.

## Test/Build Signals
Passing tests provide strong evidence that `zip` preserves pairwise consumption, length limits, side-effect order, and panic safety.
