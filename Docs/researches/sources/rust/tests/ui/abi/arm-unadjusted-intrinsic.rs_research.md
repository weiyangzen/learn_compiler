# Research: sources/rust/tests/ui/abi/arm-unadjusted-intrinsic.rs

## Purpose
This ABI UI test focuses on `arm unadjusted intrinsic`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[arm] compile-flags: --target arm-unknown-linux-gnueabi" "[arm] needs-llvm-components: arm" Compiletest directives include `build-pass`, `revisions: arm`, `revisions: aarch64`, `ignore-backends: gcc`.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- struct `pub struct int8x16_t`
- impl block `impl Copy for int8x16_t {}`
- struct `pub struct int8x16x4_t`
- impl block `impl Copy for int8x16x4_t {}`
- function `pub unsafe fn vld1q_s8_x4(a: *const i8) -> int8x16x4_t`
- foreign block `extern "unadjusted"`
- function `fn vld1q_s8_x4_(a: *const i8) -> int8x16x4_t`
- ABI strings exercised: `unadjusted`
- import `use minicore::*`
- crate dependency `extern crate minicore`
- attributes include `#![feature(`, `#[repr(simd)]`, `#[repr(C)]`, `#[target_feature(enable = "neon")]`, `#[cfg_attr(target_arch = "arm", target_feature(enable = "v7"))]`, `#[cfg_attr(target_arch = "arm", link_name = "llvm.arm.neon.vld1x4.v16i8.p0i8")]`, `#[cfg_attr(target_arch = "aarch64", link_name = "llvm.aarch64.neon.ld1x4.v16i8.p0i8")]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `revisions: arm`
- compiletest directive `revisions: aarch64`
- compiletest directive `ignore-backends: gcc`
- declares `extern crate minicore`
- imports `use minicore::*`
- depends on target ABI lowering for `unadjusted`
- uses `#![no_std]`, so it depends on explicit core/lang-item, allocator, or panic-handler setup in the test crate

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `build-pass`; `revisions: arm`; `revisions: aarch64`; `ignore-backends: gcc`
- Successful code generation/linking is the key signal; runtime assertions may be absent by design.
- The source has 42 line(s), keeping the regression surface compact and reviewable.
