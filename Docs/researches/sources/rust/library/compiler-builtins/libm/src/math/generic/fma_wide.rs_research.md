# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/fma_wide.rs

## Purpose

Provides fused multiply-add using a wider hardware-backed float type.

## Important APIs/Data Structures

`fma_wide_round<F, B>`

## Control Flow

widens all operands, computes product plus addend, checks halfway narrowing cases, and corrects by one wider-precision ulp using an error term when double rounding would choose the wrong result

## Dependencies

Depends on `HFloat/DFloat widening traits, `Round`, `FpResult`, and `Status``.

## Integration Points

public `fmaf` fallback for f32 and other cases with a larger backing type

## Risks

halfway detection, exactness tests, and directed rounding limitations affect one-ulp correctness

## Test/Build Signals

covered indirectly by `math/fma.rs` tests, especially f32 issue regressions and generic spec tests
