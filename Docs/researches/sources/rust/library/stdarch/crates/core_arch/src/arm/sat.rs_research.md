# Research: sources/rust/library/stdarch/crates/core_arch/src/arm/sat.rs

## Purpose

This file implements ARM saturating integer intrinsics from ACLE section 8.4. It exposes signed and unsigned saturation of a 32-bit signed input to a compile-time selected bit width.

## Important APIs/Data Structures

- `__ssat<const WIDTH: u32>(x: i32) -> i32` saturates to a signed integer range with the requested width.
- `__usat<const WIDTH: u32>(x: i32) -> u32` saturates to an unsigned integer range with the requested width.
- Both wrappers validate `WIDTH` with `static_assert!(matches!(WIDTH, 1..=32))`.
- The extern block links to `llvm.arm.ssat` and `llvm.arm.usat`.

## Control Flow

Each public function checks the const generic width at compile time, converts it to `i32`, and calls the corresponding LLVM intrinsic. The local tests call both functions with `WIDTH = 8` and verify in-range, high-saturation, and low-saturation cases.

## Dependencies

The file depends on LLVM ARM saturation intrinsics, `static_assert!`, and `stdarch_test::assert_instr` for instruction-output checks in test builds. The parent `arm/mod.rs` includes this module for targets with `target_feature = "v6"` or docs.

## Integration Points

The public wrappers are re-exported from `arm/mod.rs` under the unstable `stdarch_arm_sat` feature. They provide ACLE-compatible names for 32-bit ARM consumers.

## Risks

- The valid width range is enforced at compile time; any future ACLE change would require updating both assertions and docs.
- The file imports `simd_test` in tests but uses ordinary `#[test]`, so cleanup could remove unused imports without behavioral change.
- These are unsafe target intrinsics and must only be used on supported ARM targets.

## Test/Build Signals

The `test_ssat` and `test_usat` unit tests verify simple `WIDTH = 8` behavior. `assert_instr("ssat")` and `assert_instr("usat")` check instruction selection in suitable test builds.
