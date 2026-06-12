# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/rdrand.rs

## Purpose

This file exposes RDRAND and RDSEED intrinsics for retrieving hardware-generated random values or entropy-seeded values from Intel x86 processors.

## Important APIs/Data Structures

The public APIs are `_rdrand16_step`, `_rdrand32_step`, `_rdseed16_step`, and `_rdseed32_step`. Each accepts a mutable reference to the destination integer and returns an `i32` status flag: `1` means a value was generated and stored, `0` means no value was available.

The LLVM bindings return tuple shapes `(u16, i32)` or `(u32, i32)`: `x86_rdrand16_step`, `x86_rdrand32_step`, `x86_rdseed16_step`, and `x86_rdseed32_step`.

## Control Flow

Each wrapper calls the matching LLVM intrinsic, destructures the returned `(value, flag)` tuple, writes the value into the caller-provided mutable reference, and returns the flag. The wrappers are safe Rust functions, with the actual intrinsic calls contained in small unsafe blocks.

## Dependencies

The file depends on `unsafe extern "unadjusted"` LLVM intrinsic bindings and test-only `stdarch_test::assert_instr`. There are no SIMD vector dependencies.

## Integration Points

`x86/mod.rs` reexports these APIs under the stable `simd_x86` feature. `_rdrand*` wrappers require `#[target_feature(enable = "rdrand")]`, while `_rdseed*` wrappers require `#[target_feature(enable = "rdseed")]`.

## Risks

Callers must check the returned status before trusting the stored value. The API always writes whatever value LLVM returns, even when the status is `0`; this follows the intrinsic shape but means the destination should not be treated as fresh randomness on failure. Hardware availability and runtime feature detection are required for portable use.

## Test/Build Signals

There is no local runtime test module in this file. Instruction emission is checked with `assert_instr(rdrand)` and `assert_instr(rdseed)` in test builds. Broader build signal comes from compiling the tuple-returning unadjusted intrinsic declarations.
