# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/bt.rs

## Purpose

`bt.rs` exposes x86_64 bit-test memory intrinsics and their set, reset, and complement variants.

## Important APIs/Data Structures

Public unsafe APIs are `_bittest64`, `_bittestandset64`, `_bittestandreset64`, and `_bittestandcomplement64`. A local `bt!` macro formats AT&T inline assembly differently for 32-bit and 64-bit pointer widths.

## Control Flow

Each function emits inline assembly for `btq`, `btsq`, `btrq`, or `btcq`, then uses `setc` to return the previous bit in the carry flag as `u8`. The read-only variant uses `options(readonly, nostack, pure, att_syntax)`, while mutating variants omit purity.

## Dependencies

Dependencies are `crate::arch::asm`, pointer-width cfgs, stable bittest feature attributes, and `stdarch_test::assert_instr`.

## Integration Points

The module is re-exported from `x86_64/mod.rs` under `simd_x86_bittest`, offering Windows/Intel-style bit-test intrinsics in the Rust architecture API.

## Risks

Risks include raw pointer validity, bit-index addressing semantics across memory words, inline assembly constraints, Miri incompatibility, and pointer-width formatting for x32 targets.

## Test/Build Signals

Tests are ordinary `#[test]` functions ignored under Miri; they mutate local `i64` values and verify returned old-bit values across set, reset, and complement operations.
