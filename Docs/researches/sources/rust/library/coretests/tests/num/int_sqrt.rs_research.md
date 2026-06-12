# Research: sources/rust/library/coretests/tests/num/int_sqrt.rs

## Purpose
This file tests integer square root APIs for all signed and unsigned primitive integer types, including `isqrt`, `checked_isqrt`, and `NonZero<T>::isqrt`.

## Important APIs and Data Structures
The top-level `tests!` macro generates per-type modules. The `signed_check!` macro defines a consistency helper for signed types, ensuring nonnegative `isqrt` matches `checked_isqrt` and negative values return `None` or panic. The `unsigned_check!` macro defines a helper that compares primitive `isqrt` with `NonZero<T>::isqrt`.

## Control Flow
For each type, `isqrt` checks the first and last 128 values, powers of two minus one, powers of two, and the type minimum. It verifies the mathematical invariant `r*r <= n < (r+1)*(r+1)` with overflow-aware checked multiplication.

`isqrt_extended`, skipped under Miri, walks the first and last 1,024 perfect-square neighborhoods. It checks exact squares, values halfway to adjacent squares, and one-less-than-next-square values using incremental odd-number square construction.

## Dependencies
The file depends on primitive integer `isqrt`/`checked_isqrt`, `core::num::NonZero`, checked arithmetic, and `std::panic::catch_unwind` when panic strategy is unwind.

## Integration Points
This standalone numeric suite complements the integer macro tests by deeply testing square-root-specific contracts across all integer widths and signedness.

## Risks
The extended tests are expensive and disabled under Miri. Signed negative panic checks only run when panic unwinding is enabled. Overflow-aware invariant checks must be carefully maintained for maximum-width cases.

## Test/Build Signals
Passing tests show integer square root results satisfy mathematical bounds, signed checked behavior rejects negatives, unchecked signed calls panic for negatives when observable, and unsigned `NonZero` results match primitive results.
