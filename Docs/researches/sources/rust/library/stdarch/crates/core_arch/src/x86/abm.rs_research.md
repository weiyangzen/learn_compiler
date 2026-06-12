# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/abm.rs

## Purpose

This file implements the x86 Advanced Bit Manipulation wrappers for leading-zero count and population count. It covers the `_lzcnt_u32` and `_popcnt32` intrinsic APIs and documents that `LZCNT` and `POPCNT` are controlled by separate CPUID feature bits.

## Important APIs/Data Structures

- `_lzcnt_u32(x: u32) -> u32` is a stable `simd_x86` intrinsic wrapper requiring `#[target_feature(enable = "lzcnt")]`. It returns the number of leading zero bits and returns 32 for zero input.
- `_popcnt32(x: i32) -> i32` is a stable `simd_x86` intrinsic wrapper requiring `#[target_feature(enable = "popcnt")]`. It returns the number of set bits in the 32-bit input.
- Both functions are `pub const fn` under the unstable `stdarch_const_x86` const feature and are implemented with Rust integer methods: `leading_zeros()` and `count_ones()`.

## Control Flow

There is no complex control flow. Each public wrapper delegates directly to the corresponding primitive integer operation and relies on `#[target_feature]` plus test-time instruction assertions to preserve the intended machine-instruction lowering.

The test module defines one SIMD-gated test for each intrinsic:

- `test_lzcnt_u32` checks a small binary value returns 25 leading zeros.
- `test_popcnt32` checks the same bit pattern contains four set bits.

## Dependencies

- Test-only dependency on `stdarch_test::assert_instr` for instruction matching.
- Test-only dependency on `stdarch_test::simd_test` and `crate::core_arch::assert_eq_const`.
- Public use path is via `crate::core_arch::x86::*` inside tests.
- Documentation references Intel and AMD manuals plus a Wikipedia overview, but implementation is local and uses core integer APIs.

## Integration Points

- The APIs are part of the x86 `core_arch` intrinsic surface and are imported by users through the x86 architecture module.
- `#[target_feature(enable = "...")]` ties each function to CPU feature gating and expected code generation.
- `#[cfg_attr(test, assert_instr(...))]` integrates with stdarch assembly tests to assert `lzcnt` and `popcnt` instructions appear.
- Const stability annotations integrate with rustc feature gating for compile-time evaluation.

## Risks

- Calling these functions without ensuring the target CPU supports the matching feature can be unsound at the machine-code level, as with other target-feature intrinsics.
- `_popcnt32` accepts `i32` but treats the value as a 32-bit bit pattern through `count_ones`; signedness should not be interpreted arithmetically.
- The const implementation must continue to match hardware semantics, especially `_lzcnt_u32(0) == 32`.
- Test coverage is narrow and focuses on one representative bit pattern per intrinsic.

## Test/Build Signals

- Local tests exercise both APIs and their const-friendly behavior.
- `assert_instr(lzcnt)` and `assert_instr(popcnt)` are the key codegen signals.
- Build failures would likely come from target-feature attribute changes, stability annotation drift, or mismatches between Rust primitive lowering and expected instruction checks.
