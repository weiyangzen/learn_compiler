# Research: sources/rust/library/coretests/tests/iter/range.rs

## Purpose
This file tests range iterators across numeric, character, ASCII character, inclusive, open-ended, nonzero, exact-size, double-ended, step, fold, and trusted-random-access behavior.

## Important APIs/Data Structures
The tests use `Range`, `RangeInclusive`, `RangeFrom`, `Step`, `NonZero` integer types, `AsciiChar`, `size_hint`, `len`, `nth`, `nth_back`, `advance_by`, `fold`, `try_fold`, `rfold`, `last`, `min`, `max`, and `TrustedRandomAccess`.

## Control Flow
Tests construct ranges over many scalar types and consume them in direct, reverse, stepped, and folded ways. Macro helpers build nonzero arrays and ranges to cover many `NonZero*` types, with cfg branches for pointer-width-sensitive cases.

## Dependencies
The file depends on `core::ascii::Char`, `core::num::NonZero`, parent iterator helpers, target pointer width cfgs, and unstable step/trusted-random-access features.

## Integration Points
It is included by `iter/mod.rs` and protects the range implementations that underpin many loops and iterator optimizations.

## Risks
High-risk areas are overflow at type bounds, inclusive end-state representation, exact-size length computation, nonzero stepping, character validity, and platform-width differences.

## Test/Build Signals
Passing tests signal robust range iteration semantics across scalar types, edge bounds, and optimized iteration paths.
