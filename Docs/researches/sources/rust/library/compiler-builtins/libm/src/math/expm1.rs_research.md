# Research: sources/rust/library/compiler-builtins/libm/src/math/expm1.rs

## Purpose

Implements double-precision `exp(x) - 1` accurately for small x.

## Important APIs/Data Structures

`expm1(x: f64)` with ln2 split constants, overflow threshold, and `Q1..Q5` coefficients.

## Control Flow

Filters huge and non-finite inputs, reduces by ln2, evaluates a rational correction on the primary range, then reconstructs `2^k*(1+r)-1` with special paths for small k to avoid cancellation.

## Dependencies

Depends on raw bit construction and `force_eval!`.

## Integration Points

Public f64 expm1 entry used by cosh and as a stable primitive for callers.

## Risks

Cancellation-sensitive reconstruction and threshold-specific branches are high risk.

## Test/Build Signals

Local sanity test checks `expm1(1.1)`; broader reference tests should cover tiny and threshold cases.
