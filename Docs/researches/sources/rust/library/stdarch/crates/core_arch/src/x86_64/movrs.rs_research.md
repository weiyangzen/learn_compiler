# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/movrs.rs

## Purpose

`movrs.rs` exposes unstable x86 MOVRS read-shared load intrinsics for 8-, 16-, 32-, and 64-bit integer memory operands.

## Important APIs/Data Structures

Public unsafe APIs are `_movrs_i8`, `_movrs_i16`, `_movrs_i32`, and `_movrs_i64`. Each wraps an `extern "unadjusted"` LLVM intrinsic such as `llvm.x86.movrsqi` or `llvm.x86.movrsdi`.

## Control Flow

Each function is target-feature-gated for `movrs`, loads from the caller-provided raw pointer through the LLVM intrinsic, and returns the loaded scalar. Tests read local integers and compare equality.

## Dependencies

Dependencies include unstable `movrs_target_feature`, LLVM MOVRS intrinsics, target-vendor cfgs that skip instruction assertions on Apple, and `stdarch_test`.

## Integration Points

The module is re-exported from `x86_64/mod.rs` as an unstable architecture feature and fits into the same public API surface as other instruction-family wrappers.

## Risks

Risks include raw pointer validity, target support churn for an unstable feature, Apple assembler/codegen differences, and unclear performance or cache-sharing expectations.

## Test/Build Signals

Test signals are `simd_test(enable = "movrs")` functional load checks and conditional `assert_instr(movrs)` outside Apple vendor targets.
