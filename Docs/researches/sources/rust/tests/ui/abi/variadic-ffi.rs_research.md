# Research: sources/rust/tests/ui/abi/variadic-ffi.rs

## Purpose
This ABI UI test focuses on `variadic ffi`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `run-pass`, `ignore-backends: gcc`.

## Important APIs/Data Structures
- foreign block `extern "C"`
- function `fn rust_interesting_average(_: u64, ...) -> f64`
- function `fn rust_valist_interesting_average(_: u64, _: VaList) -> f64`
- function `fn rust_va_list_next_i32(_: *mut VaList<'_>) -> i32`
- function `pub unsafe extern "C" fn test_valist_forward(n: u64, ap: ...) -> f64`
- function `pub unsafe extern "C-unwind" fn c_unwind_can_forward(n: u64, ap: ...) -> f64`
- function `pub unsafe extern "C" fn test_va_copy(_: u64, mut ap: ...)`
- function `pub unsafe extern "C" fn test_ref(mut ap: ...)`
- function `pub fn main()`
- function `unsafe fn call(fp: unsafe extern "C" fn(u64, ...) -> f64)`
- ABI strings exercised: `C`, `C-unwind`
- Feature gates used: `c_variadic`
- import `use std::ffi::VaList`
- attributes include `#![feature(c_variadic)]`, `#[link(name = "rust_test_helpers", kind = "static")]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(rust_valist_interesting_average(2, ap2) as i64, 30);`; `assert_eq!(rust_valist_interesting_average(2, ap2) as i64, 50);`; `assert_eq!(rust_valist_interesting_average(2, ap2) as i64, 70);`; `assert_eq!(rust_va_list_next_i32(&mut ap), 2);`; `assert_eq!(rust_va_list_next_i32(&mut ap), 4);`; `assert_eq!(rust_va_list_next_i32(&mut ap), 8);`; `assert!(rust_interesting_average(0).is_nan());`
- The file contains 15 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `ignore-backends: gcc`
- imports `use std::ffi::VaList`
- depends on target ABI lowering for `C`, `C-unwind`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`; `ignore-backends: gcc`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 100 line(s), keeping the regression surface compact and reviewable.
