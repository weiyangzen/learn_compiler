# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/adx.rs

## Purpose
This file implements x86_64 add-with-carry and subtract-with-borrow intrinsics, including the ADX-specific carry-chain variant.

## Important APIs/Data Structures
- `_addcarry_u64(c_in, a, b, out)` adds two `u64` values plus carry-in and writes the low result through `out`, returning carry-out.
- `_addcarryx_u64(c_in, a, b, out)` is the ADX target-feature variant.
- `_subborrow_u64(c_in, a, b, out)` subtracts `b` and borrow-in from `a`, writes the low result, and returns borrow-out.
- LLVM externs use `"unadjusted"` ABI and pointer output parameters.

## Control Flow
The public functions call LLVM `addcarry.64`, `addcarryx.u64`, and `subborrow.64` intrinsics, passing the mutable output reference as a raw pointer. `_addcarryx_u64` is gated with `#[target_feature(enable = "adx")]`; the plain add/sub forms are not ADX-gated.

## Dependencies
- Uses LLVM externs `llvm.x86.addcarry.64`, `llvm.x86.addcarryx.u64`, and `llvm.x86.subborrow.64`.
- Test builds import `stdarch_test::assert_instr`.

## Integration Points
These APIs are used by multi-precision arithmetic code that needs explicit carry/borrow chains. They integrate into the x86_64 intrinsic namespace rather than the shared x86 file because the operations require 64-bit registers.

## Risks
- Output is written through a mutable reference; aliasing expectations and result ordering must match the intrinsic contract.
- Carry-in is a `u8`; only the low carry bit is meaningful, so callers should not pass arbitrary byte values expecting wider behavior.
- `_addcarryx_u64` requires ADX at runtime/static target level.

## Test/Build Signals
The test module covers overflow, no-overflow, carry-in, and borrow-in cases. `assert_instr` expects `adc` for add-carry forms and `sbb` for subtract-borrow. The ADX variant test is gated with `#[simd_test(enable = "adx")]`.
