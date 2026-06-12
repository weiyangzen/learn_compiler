# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/fma.rs

## Purpose

Provides generic fused multiply-add when no wider float or hardware FMA is available.

## Important APIs/Data Structures

`fma_round<F>` and internal `Norm<F>`

## Control Flow

normalizes operands into guarded integer significands, widens the product, aligns the addend, performs signed add/subtract with sticky bits, then scales and reports underflow where detected

## Dependencies

Depends on `Float`, integer widening traits, `Round`, `FpResult`, `Status`, and generic `scalbn``.

## Integration Points

public `fma` fallback and x86 runtime fallback

## Risks

subnormal alignment, sticky-bit rounding, zero sign, NaN/inf delegation, and underflow status are all high-risk numerical details

## Test/Build Signals

tests in `math/fma.rs` exercise zero-sign rules, f64 underflow expectations, historical segfaults, and issue-specific bit results
