# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/adx.rs

## Purpose

This file implements x86 carry/borrow arithmetic intrinsics associated with ADX-style APIs for 32-bit operands. It exposes add-with-carry, ADX-gated add-with-carry, and subtract-with-borrow wrappers that write the arithmetic result through a mutable output reference and return the carry or borrow flag as `u8`.

## Important APIs/Data Structures

- LLVM externs:
  - `llvm.x86.addcarry.32` maps to `fn llvm_addcarry_u32(a: u8, b: u32, c: u32) -> (u8, u32)`.
  - `llvm.x86.subborrow.32` maps to `fn llvm_subborrow_u32(a: u8, b: u32, c: u32) -> (u8, u32)`.
- `_addcarry_u32(c_in, a, b, out) -> u8` computes `a + b + c_in`, writes the wrapped 32-bit result into `out`, and returns carry-out.
- `_addcarryx_u32(c_in, a, b, out) -> u8` is the ADX-target-feature form. It delegates to `_addcarry_u32`.
- `_subborrow_u32(c_in, a, b, out) -> u8` computes `a - b - c_in`, writes the wrapped 32-bit result into `out`, and returns borrow-out.

## Control Flow

The wrappers are direct:

1. Call the corresponding LLVM intrinsic in an unsafe block.
2. Destructure the returned tuple into flag and result.
3. Write the result to `*out`.
4. Return the flag.

`_addcarryx_u32` adds the `#[target_feature(enable = "adx")]` gate but otherwise calls `_addcarry_u32`, so behavior remains centralized in the non-ADX helper.

## Dependencies

- Test-only dependency on `stdarch_test::assert_instr` for expected `adc` and `sbb` instruction checks.
- Test-only dependency on `stdarch_test::simd_test`.
- Public test imports use `crate::core_arch::x86::*`.
- Runtime implementation depends on the LLVM x86 addcarry/subborrow intrinsics and Rust mutable references for the output operand.

## Integration Points

- The APIs are stable under `simd_x86_adx` since Rust 1.33.
- `_addcarryx_u32` integrates with CPU feature checking through `#[target_feature(enable = "adx")]`.
- Instruction assertions expect add-carry wrappers to lower to `adc` and sub-borrow to lower to `sbb`.
- These functions are intended to be used by multi-precision integer arithmetic code that chains carry or borrow flags across limbs.

## Risks

- `c_in` is typed as `u8`, but semantically represents a carry or borrow flag. Values other than 0 or 1 may depend on LLVM intrinsic expectations and should be treated carefully by callers.
- The result is returned through `&mut u32`; aliasing `out` with data used to compute inputs is controlled by Rust's borrowing rules at the API boundary, but unsafe or FFI callers must preserve that contract.
- `_addcarry_u32` has no explicit target-feature attribute, while `_addcarryx_u32` does. The distinction matters for callers expecting ADX gating versus baseline carry instruction behavior.
- The file only implements 32-bit variants; any 64-bit or architecture-specific extension lives elsewhere.

## Test/Build Signals

- `test_addcarry_u32` covers wraparound, no-wrap, carry-in, and normal addition cases.
- `test_addcarryx_u32` repeats the same cases under `#[simd_test(enable = "adx")]`.
- `test_addcarryx_u32_2` checks a simple carry-in result of 6.
- `test_subborrow_u32` covers underflow, no-underflow, borrow-in, and normal subtraction cases.
- Build/codegen checks are driven by `assert_instr(adc)` and `assert_instr(sbb)` plus the availability of the LLVM intrinsic link names.
