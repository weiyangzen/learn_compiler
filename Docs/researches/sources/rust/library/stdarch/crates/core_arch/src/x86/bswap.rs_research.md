# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/bswap.rs

## Purpose

This file implements the x86 `_bswap` intrinsic for reversing the byte order of a 32-bit integer. It is a minimal scalar wrapper around Rust's `swap_bytes` method, exposed through the stdarch x86 intrinsic namespace.

## Important APIs and Data Structures

The only public API is `pub const fn _bswap(x: i32) -> i32`. It takes and returns `i32`, preserving the bit pattern while reversing byte order. There are no custom data structures or vector wrappers.

The function is stable under `simd_x86` since 1.27.0 and const-capable under `stdarch_const_x86`.

## Control Flow

Control flow is a single expression: `_bswap` calls `x.swap_bytes()`. There is no explicit target feature, runtime check, unsafe code, extern intrinsic, or fallback path.

## Dependencies

The production code has no imports beyond test-only `stdarch_test::assert_instr`. Tests import `crate::core_arch::assert_eq_const`, `stdarch_test::simd_test`, and `super::*`.

## Integration Points

The wrapper integrates with the public x86 intrinsic namespace using Intel's `_bswap` name and documentation. The test attribute `#[cfg_attr(test, assert_instr(bswap))]` connects the pure Rust implementation to codegen expectations, relying on LLVM to lower `swap_bytes` to the x86 `bswap` instruction.

## Risks

The function's value semantics are simple, but signedness can be a source of caller confusion: `i32` is used because that is the intrinsic signature, yet byte swapping is purely bitwise. The result may be negative if the reversed high bit is set.

The main build risk is instruction selection. A backend could legally compute the same value with shifts and ors, but the stdarch test expects the `bswap` mnemonic.

## Test and Build Signals

The in-file test is a `const fn` under `#[simd_test]` and checks `0x0EADBE0F` to `0x0FBEAD0E` plus zero preservation. The instruction assertion checks for `bswap`. No project build was run for this report; findings are from direct inspection of the listed source file only.
