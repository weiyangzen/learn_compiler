# Research: sources/rust/library/compiler-builtins/builtins-test-intrinsics/tests/aeabi_memset.rs

## Purpose

This ARM-only no-std test validates `__aeabi_memset4`, the aligned AEABI memset routine exported by compiler-builtins.

## Important APIs/Data Structures

The file declares `unsafe extern "aapcs" fn __aeabi_memset4(dest: *mut u8, n: usize, c: u32)`. The `Aligned` wrapper provides an eight-byte array with 4-byte alignment. Each test checks one requested byte count from zero through eight.

## Control Flow

For each length-specific test, the code creates aligned buffers initialized with either zeroes or ones, calls `__aeabi_memset4` with fill value `0xdeadbeef`, and asserts that exactly the first `n` bytes become `0xef` while the rest remain unchanged. The `zero` test verifies that length zero is a no-op for different initial buffer contents.

## Dependencies

The file is cfg-gated to ARM Linux non-GNU/non-musl targets and uses `#![feature(compiler_builtins_lib)]`, `#![no_std]`, `compiler_builtins`, `core::mem`, `utest_cortex_m_qemu`, and `utest_macros`.

## Integration Points

It is part of the specialized `builtins-test-intrinsics` crate and complements the `aeabi_memclr` and `aeabi_memcpy` tests. It specifically validates the ARM ABI argument order and low-byte fill behavior for `c`.

## Risks

The test covers only small aligned buffers and does not validate unaligned memset, large lengths, or performance paths. It assumes the low byte of `0xdeadbeef` is the fill byte, so any ABI/signature mismatch can show up as incorrect byte values.

## Test/Build Signals

Passing all length cases signals correct no-op behavior for zero length, correct prefix fill for 1-8 bytes, and preservation of bytes after the requested count. Compile/link success confirms the symbol is exported for the ARM test target.
