# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/xsave.rs

## Purpose
This file implements x86 XSAVE-family intrinsics for saving/restoring extended processor state and reading/writing extended control registers.

## Important APIs/Data Structures
- `_xsave`, `_xrstor`, `_xsaveopt`, `_xsavec`, `_xsaves`, and `_xrstors` save or restore processor state from 64-byte-aligned memory using a `u64` state mask.
- `_xsetbv` writes an XCR value and `_xgetbv` reads an XCR value.
- `_XCR_XFEATURE_ENABLED_MASK` identifies XCR0.
- Test-only `XsaveArea` allocates a 64-byte-aligned boxed buffer sized from `CPUID.(EAX=0DH,ECX=0):ECX`.

## Control Flow
Public wrappers split the `u64` mask or value into high and low `u32` halves for LLVM intrinsics. Feature gating distinguishes base `xsave`, `xsaveopt`, `xsavec`, and `xsaves` requirements. Tests allocate aligned areas, save state, restore state, and save again under feature-gated `#[simd_test]` functions.

## Dependencies
- Uses LLVM externs for `llvm.x86.xsave`, `xrstor`, `xsetbv`, `xgetbv`, `xsaveopt`, `xsavec`, `xsaves`, and `xrstors`.
- Test code imports `std::boxed::Box`, `crate::core_arch::x86::*`, and `stdarch_test::simd_test`.
- Depends on `__cpuid` in tests to size the XSAVE buffer.

## Integration Points
This module is part of the x86 low-level processor-state API. Other tests can reuse `tests::XsaveArea` through the test-only re-export. Users must combine these functions with CPU feature detection and OS support for enabled XSTATE components.

## Risks
- All state-save/restore APIs are unsafe because memory must be valid, writable/readable as appropriate, and 64-byte aligned.
- Restoring processor state can affect floating-point/SIMD registers and is unsuitable for Miri, so tests are ignored under Miri.
- `_xsetbv` is privileged or context-sensitive on normal systems and can fault if used incorrectly.
- Mask bits and XCR0/IA32_XSS interaction are hardware-defined and easy to misuse.

## Test/Build Signals
Tests are guarded by `#[simd_test(enable = "xsave")]` and related feature gates, with Miri ignores for unsupported register save/restore behavior. `assert_instr` checks `xsave`, `xrstor`, `xsetbv`, `xgetbv`, `xsaveopt`, `xsavec`, `xsaves`, and `xrstors`.
