# Research: sources/rust/library/core/src/intrinsics/fallback.rs

## Purpose

`intrinsics/fallback.rs` provides Rust fallback implementations for selected core intrinsics so they can be used by fallback MIR and tested independently.

## Important APIs and Data Structures

- Const trait `CarryingMulAdd` implements widening multiply-add with carry.
- `wide_mul_u128` implements full-width `u128 * u128`.
- Const trait `DisjointBitOr` implements unchecked bitwise-or under a no-overlap precondition.
- Const trait `FunnelShift` implements unchecked funnel left/right shifts for unsigned integers.
- Const trait `CarrylessMul` implements polynomial/carryless multiplication.

## Control Flow

Small integer `carrying_mul_add` implementations widen operands to a double-width type. The `u128` path splits into 64-bit halves, combines partial products, then folds addends and carries. `DisjointBitOr` assumes no overlapping set bits before OR. Funnel shifts check the shift precondition through `assume`, special-case zero, then combine opposite shifts with disjoint OR. Carryless multiplication loops over set bits of the right operand and xors shifted copies.

## Dependencies

The file depends on sibling intrinsics such as `assume`, `disjoint_bitor`, `unchecked_shl`, and `unchecked_shr`, target pointer width type aliases, and const trait feature gates.

## Integration Points

Fallback MIR can call these Rust definitions when backend intrinsics are unavailable or when tests need portable behavior. The parent `intrinsics` module exposes the corresponding intrinsic surface.

## Risks

Many functions encode unsafe preconditions with `assume`; violating them is UB or at least incorrect fallback behavior. Signed 128-bit high-half math must account for sign extension. Shift fallbacks are only implemented for unsigned types because signed right shifts would not produce disjoint bits.

## Test and Build Signals

Signals include intrinsic fallback tests on platforms without native lowering, const-eval tests, Miri precondition checks, arithmetic vector tests for carries/high halves, and target-pointer-width builds for `usize`/`isize`.
