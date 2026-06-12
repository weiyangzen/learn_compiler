# Research: sources/rust/library/stdarch/crates/core_arch/src/aarch64/rand.rs

## Purpose

This file exposes unstable AArch64 random-number intrinsics corresponding to Arm ACLE random number generation operations. It wraps LLVM intrinsics for `RNDR` and `RNDRRS`, writes the returned 64-bit value through a caller-provided pointer, and reports the hardware status as an integer.

## Important APIs and Data Structures

- `unsafe extern "unadjusted"` declares `rndr_` linked to `llvm.aarch64.rndr` and `rndrrs_` linked to `llvm.aarch64.rndrrs`.
- `#[repr(C)] struct Tuple { bits: u64, status: bool }` models the two-value result returned by the LLVM intrinsics: random bits and a success/failure status flag.
- `pub unsafe fn __rndr(value: *mut u64) -> i32` reads from the random number generator and stores the returned bits into `*value`.
- `pub unsafe fn __rndrrs(value: *mut u64) -> i32` reseeds the random number generator, then stores returned bits into `*value`.
- Both public functions require `#[target_feature(enable = "rand")]` and are unstable under `stdarch_aarch64_rand` with issue `153514`.

## Control Flow

Both public functions follow the same straight-line pattern:

1. Call the corresponding LLVM intrinsic.
2. Destructure the returned `Tuple` into `bits` and `status`.
3. Write `bits` into the raw output pointer.
4. Return `status as i32`.

There is no explicit branch for success or failure in this wrapper. The LLVM intrinsic is expected to encode the failure case by returning zero bits and a status value that the function converts to a non-zero integer.

## Dependencies

- LLVM provides the target intrinsics `llvm.aarch64.rndr` and `llvm.aarch64.rndrrs`.
- The AArch64 `rand` target feature is required for code generation of both public functions.
- `stdarch_test::assert_instr` is imported under `cfg(test)` for codegen checks.
- The module documentation references ACLE random number generation intrinsics, and the API naming mirrors the double-underscore ACLE names.

## Integration Points

- This file contributes architecture-specific functions to the AArch64 stdarch surface.
- The raw-pointer output convention matches C/ACLE-style intrinsics, making it easier to preserve expected signatures in Rust's architecture module.
- Both wrappers use `#[cfg_attr(test, assert_instr(mrs))]`, reflecting that the hardware random values are accessed through system-register reads lowered as `mrs` instructions.
- The unstable feature gate isolates the API while behavior and exact status conventions are still being tracked.

## Risks

- The public functions are unsafe because they write through `*mut u64`; passing a null, dangling, misaligned, or otherwise invalid pointer causes undefined behavior.
- The returned `status as i32` relies on LLVM's `bool` result convention matching the documented "zero on success, non-zero on failure" wrapper contract. Any mismatch between hardware condition flags, LLVM tuple layout, or ACLE expectation would invert or corrupt status reporting.
- `Tuple` layout is marked `repr(C)`, but its compatibility with the LLVM intrinsic return ABI is a critical assumption.
- These intrinsics require hardware and OS support for the AArch64 random feature. Building or running without `+rand` should be rejected or gated by target-feature checks.
- As unstable APIs, names, status behavior, or safety documentation may still change.

## Test and Build Signals

- Both wrappers carry `assert_instr(mrs)` under test, giving a codegen signal that the compiler lowers the intrinsic to a system-register read.
- There are no local runtime tests in this file. Runtime testing would need AArch64 hardware or emulation exposing the `rand` target feature and would still need to handle legitimate random-generation failure.
- I did not run tests for this research pass. The most relevant validation would be the stdarch codegen test suite for AArch64 with `+rand`.
