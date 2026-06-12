# Research: sources/rust/tests/ui/abi/c-stack-returning-int64.rs

## Purpose
This ABI UI test focuses on `c stack returning int64`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `run-pass`, `ignore-sgx no libc`.

## Important APIs/Data Structures
- foreign block `extern "C"`
- function `pub fn atol(x: *const c_char) -> c_long`
- function `pub fn atoll(x: *const c_char) -> c_longlong`
- function `fn atol(s: String) -> isize`
- function `fn atoll(s: String) -> i64`
- function `pub fn main()`
- ABI strings exercised: `C`
- import `use std::ffi::CString`
- import `use std::ffi::{c_char, c_long, c_longlong}`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(atol("1024".to_string()) * 10, atol("10240".to_string()));`; `assert_eq!(`
- The file contains 2 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `ignore-sgx no libc`
- imports `use std::ffi::CString`
- imports `use std::ffi::{c_char, c_long, c_longlong}`
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`; `ignore-sgx no libc`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 31 line(s), keeping the regression surface compact and reviewable.
