# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/tbm.rs

## Purpose
This file implements x86 Trailing Bit Manipulation (TBM) intrinsics for 32-bit operands, including one immediate bit-field extract and several bit-twiddling transforms.

## Important APIs/Data Structures
- `_bextri_u32<const CONTROL>` extracts a bit field using an immediate control byte/word.
- Const bit transforms include `_blcfill_u32`, `_blci_u32`, `_blcic_u32`, `_blcmsk_u32`, `_blcs_u32`, `_blsfill_u32`, `_blsic_u32`, `_t1mskc_u32`, and `_tzmsk_u32`.
- Data is plain `u32`; no SIMD vector type is involved.

## Control Flow
`_bextri_u32` validates `CONTROL` and calls the LLVM TBM bit-field extract intrinsic. The other operations are implemented as const functions using equivalent integer formulas for the TBM instructions, such as combinations of `x`, `x + 1`, `x - 1`, negation, OR, AND, and complement.

## Dependencies
- Uses LLVM externs for `llvm.x86.tbm.bextri.u32`.
- Uses `stdarch_test::assert_instr` under tests.
- Depends on core integer operations and `static_assert_uimm_bits!`.

## Integration Points
This module supplies AMD TBM functions in the x86 intrinsic namespace. It participates in the stdarch test harness through `#[simd_test(enable = "tbm")]`.

## Risks
- TBM is a legacy AMD-specific feature with limited hardware availability.
- Const formula implementations must preserve wrapping behavior and edge cases such as `0`, `u32::MAX`, and single-bit values.
- Immediate control encoding for `_bextri_u32` must match the hardware start/length fields.

## Test/Build Signals
Tests cover each transform and use `assert_instr` for TBM mnemonics such as `bextri`, `blcfill`, `blci`, `blcic`, `blcmsk`, `blcs`, `blsfill`, `blsic`, `t1mskc`, and `tzmsk`. Const evaluation support is signaled by the `stdarch_const_x86` annotations on most functions.
