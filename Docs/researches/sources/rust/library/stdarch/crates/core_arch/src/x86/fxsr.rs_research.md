# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/fxsr.rs

## Purpose

This file implements x86 FXSR intrinsics for fast save and restore of floating-point, MMX, XMM, and MXCSR processor state. It exposes `_fxsave` and `_fxrstor` wrappers over LLVM x86 intrinsics.

## Important APIs and Data Structures

The public APIs are `pub unsafe fn _fxsave(mem_addr: *mut u8)` and `pub unsafe fn _fxrstor(mem_addr: *const u8)`. Both require `#[target_feature(enable = "fxsr")]` and are stable under `simd_x86` since 1.27.0.

The architectural data structure is not represented by a Rust struct in production code. Instead, callers provide a raw pointer to a 512-byte, 16-byte-aligned memory region. The test module defines a local `#[repr(align(16))] FxsaveArea { data: [u8; 512] }` helper to satisfy this requirement.

## Control Flow

`_fxsave` forwards `mem_addr` to the linked `llvm.x86.fxsave` intrinsic. `_fxrstor` forwards `mem_addr` to `llvm.x86.fxrstor`. There is no validation of size, alignment, or pointer validity.

## Dependencies

The file declares `unsafe extern "C"` functions `fxsave` and `fxrstor` with LLVM link names. Test-only dependencies include `stdarch_test::assert_instr`, `stdarch_test::simd_test`, and x86 module imports.

## Integration Points

This module integrates with the x86 stdarch namespace and the LLVM backend's FXSR intrinsics. Documentation links describe FXSAVE and FXRSTOR semantics, including the 512-byte region and 16-byte alignment requirement.

Instruction assertions check `fxsave` and `fxrstor`, and the target feature annotation ensures callers compile these wrappers only with FXSR enabled.

## Risks

The main risk is unsafe memory and processor-state manipulation. The memory region must be valid for 512 bytes and 16-byte aligned. Misalignment can raise a general-protection or alignment-check exception. `_fxrstor` must receive data previously written by `_fxsave` or compatible state initialization; arbitrary bytes may fault or restore invalid processor state.

The wrappers do not expose `_fxsave64` or `_fxrstor64` variants in this file, so architecture-specific state format concerns are delegated to the LLVM intrinsic and target configuration.

## Test and Build Signals

The test module allocates two aligned 512-byte buffers, calls `_fxsave`, `_fxrstor`, then `_fxsave` again under `#[simd_test(enable = "fxsr")]`. The test is ignored under Miri because register save/restore is unsupported. It does not compare saved bytes, but it provides a smoke test that the instructions execute without fault on supported hardware.

Instruction assertions validate `fxsave` and `fxrstor`. No project build was run for this report; findings are from direct inspection of the listed source file only.
