# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/abm.rs

## Purpose
This file implements x86_64-only Advanced Bit Manipulation helpers for leading-zero count and population count on 64-bit operands.

## Important APIs/Data Structures
- `_lzcnt_u64(x: u64) -> u64` exposes the 64-bit LZCNT operation.
- `_popcnt64(x: i64) -> i32` exposes 64-bit POPCNT with the C intrinsic-compatible signed input type.
- Both APIs use scalar integer types only.

## Control Flow
`_lzcnt_u64` returns `x.leading_zeros() as u64` under `#[target_feature(enable = "lzcnt")]`. `_popcnt64` returns `x.count_ones() as i32` under `#[target_feature(enable = "popcnt")]`. There are no LLVM extern calls in this file.

## Dependencies
- Uses intrinsic lowering from Rust integer methods and target-feature annotations.
- Test builds use `stdarch_test` facilities through the test module.

## Integration Points
This module contributes x86_64-specific ABM-style functions to the public intrinsic namespace. The surrounding architecture module separates it from 32-bit x86 equivalents.

## Risks
- `_popcnt64` accepts `i64` for API compatibility but counts the raw bit pattern; signed interpretation must not affect expectations.
- LZCNT has different architectural feature identity from older BSR-style behavior.

## Test/Build Signals
Tests validate representative LZCNT and POPCNT outputs under their target features and use instruction assertions for `lzcnt` and `popcnt`. Successful const evaluation is also relevant because both functions are const-annotated behind `stdarch_const_x86`.
