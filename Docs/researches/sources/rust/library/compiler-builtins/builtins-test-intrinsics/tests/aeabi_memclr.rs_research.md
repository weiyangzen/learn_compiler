# Research: sources/rust/library/compiler-builtins/builtins-test-intrinsics/tests/aeabi_memclr.rs

## Purpose

This ARM-only no-std test validates the aligned AEABI memory clear routine `__aeabi_memclr4` provided by compiler-builtins.

## Important APIs/Data Structures

The test declares `unsafe extern "aapcs"` bindings for `__aeabi_memclr4` and `__aeabi_memset4`. `Aligned` stores an eight-byte array plus a zero-length `u32` field to force 4-byte alignment.

## Control Flow

The `memclr4` test creates an aligned buffer, confirms 4-byte alignment, then for lengths 0 through 8 fills the prefix with `0xff` via `__aeabi_memset4`, clears it via `__aeabi_memclr4`, and asserts the cleared prefix contains only zeroes.

## Dependencies

The file is gated to `target_arch = "arm"`, non-GNU/non-musl target envs, and `target_os = "linux"`. It uses `#![feature(compiler_builtins_lib)]`, `#![no_std]`, `compiler_builtins`, `utest_cortex_m_qemu`, and `utest_macros` with `panic!` redirected to `upanic!`.

## Integration Points

It integrates with the `builtins-test-intrinsics` manifest and ARM QEMU test runner. The test is a runtime complement to link-only intrinsic coverage in `src/main.rs`.

## Risks

The signature and ABI must match ARM AEABI expectations. The test only covers 4-byte-aligned buffers and small lengths up to eight bytes, so it is a focused smoke/regression check rather than exhaustive memory clear validation.

## Test/Build Signals

Passing under the ARM QEMU test runner signals that `__aeabi_memclr4` clears the requested byte count without corrupting alignment-sensitive setup. Compile/link success also confirms the symbol is exported for the configured target.
