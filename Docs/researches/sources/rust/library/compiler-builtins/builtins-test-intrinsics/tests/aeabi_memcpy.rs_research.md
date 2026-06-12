# Research: sources/rust/library/compiler-builtins/builtins-test-intrinsics/tests/aeabi_memcpy.rs

## Purpose

This ARM-only no-std test validates AEABI copy routines `__aeabi_memcpy` and `__aeabi_memcpy4`.

## Important APIs/Data Structures

The file declares `unsafe extern "aapcs"` bindings for the two copy symbols. It uses a simple `[u8; 4]` buffer for generic memcpy and an `Aligned` wrapper around `[u8; 8]` with a zero-length `u32` field for aligned memcpy4.

## Control Flow

The `memcpy` test resets a four-byte destination for each length from 0 up to 3, calls `__aeabi_memcpy`, and compares the copied prefix with the source. The `memcpy4` test repeats the pattern on an aligned eight-byte destination for lengths 0 up to 7.

## Dependencies

The test is cfg-gated to ARM Linux targets that are not GNU or musl. It depends on `compiler_builtins`, `utest_cortex_m_qemu`, `utest_macros`, `#![feature(compiler_builtins_lib)]`, `#![no_std]`, and the ARM AAPCS ABI.

## Integration Points

It integrates with the `builtins-test-intrinsics` crate and exercises memory symbols that are distinct from the floating-point and integer intrinsic link checks. It is intended for embedded-style ARM test execution through QEMU.

## Risks

The generic test does not check the length equal to the full four-byte destination because the loop stops before `dest.len()`. The aligned test likewise covers prefixes but not all possible overlap or large-copy behavior. ABI mismatches would likely appear as link or runtime failures.

## Test/Build Signals

Passing tests signal that both AEABI copy symbols can be linked and correctly copy small prefixes. Failure indicates missing symbols, incorrect ABI/signature, or incorrect byte-count handling.
