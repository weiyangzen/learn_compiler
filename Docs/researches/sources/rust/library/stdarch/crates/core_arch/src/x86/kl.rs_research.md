# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/kl.rs

## Purpose

This file implements Rust wrappers for Intel AES Key Locker and Wide Key Locker intrinsics. It provides APIs to load an internal wrapping key, encode 128-bit and 256-bit AES keys into hardware key handles, and run AES encrypt/decrypt operations using those handles.

## Important APIs/Data Structures

The public APIs are `_mm_loadiwkey`, `_mm_encodekey128_u32`, `_mm_encodekey256_u32`, `_mm_aesenc128kl_u8`, `_mm_aesdec128kl_u8`, `_mm_aesenc256kl_u8`, `_mm_aesdec256kl_u8`, and the wide eight-block variants `_mm_aesencwide128kl_u8`, `_mm_aesdecwide128kl_u8`, `_mm_aesencwide256kl_u8`, and `_mm_aesdecwide256kl_u8`.

The private packed return structs model LLVM's multi-value intrinsic results: `EncodeKey128Output`, `EncodeKey256Output`, `AesOutput`, and `WideAesOutput`. The encode outputs include a `u32` control word plus key-handle vector chunks. AES outputs include a status byte and one or eight `__m128i` results.

## Control Flow

Each wrapper calls the matching `llvm.x86.*` intrinsic and translates LLVM's return shape into the C-compatible Rust API shape. Key-encoding wrappers destructure returned key chunks, write the handle to caller memory with `ptr::write_unaligned`, and return the control word. Single-block AES wrappers destructure `(status, result)`, write the result through `output`, and return the status. Wide wrappers create an eight-element slice from the raw input pointer, pass each lane into the LLVM intrinsic, write eight output vectors via `*output.cast() = [...]`, and return the status.

## Dependencies

The file depends on `__m128i` from the x86 module and `crate::ptr` for raw pointer and unaligned writes. It uses `unsafe extern "unadjusted"` LLVM intrinsic declarations for Key Locker operations. Test code depends on `stdarch_test::simd_test`, `assert_instr`, `_mm_setzero_si128`, and `assert_eq_m128i` from the broader x86 test support.

## Integration Points

`x86/mod.rs` reexports this file under the stable `keylocker_x86` feature. APIs are split by target feature: ordinary key load/encode/single-block AES wrappers require `kl`, while eight-block wide encrypt/decrypt wrappers require `widekl`. The documented CPUID leaf `0x19` restrictions are part of the caller contract for safe hardware usage.

## Risks

This file is pointer-heavy and all public functions are unsafe. Callers must provide correctly sized and valid handle, input, and output buffers: 48 bytes for 128-bit handles, 64 bytes for 256-bit handles, and eight `__m128i` lanes for wide operations. Invalid Key Locker control bits, unsupported key restrictions, or hardware policy mismatches may trigger general protection exceptions. Struct layout must continue matching LLVM's unadjusted ABI; the `repr(C, packed)` declarations are therefore central.

## Test/Build Signals

Tests encode zero keys, then exercise encrypt/decrypt round trips for 128-bit and 256-bit handles. Wide tests process arrays of eight zero `__m128i` values and confirm round-trip zero results. All runtime tests are feature-gated with `#[simd_test(enable = "kl")]` or `#[simd_test(enable = "widekl")]`, and instruction emission is checked with `assert_instr` for each wrapper.
