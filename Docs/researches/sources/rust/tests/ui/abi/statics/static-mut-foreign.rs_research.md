# Research: sources/rust/tests/ui/abi/statics/static-mut-foreign.rs

## Purpose
This ABI UI test focuses on `static mut foreign`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "Constants (static variables) can be used to match in patterns, but mutable" "statics cannot. This ensures that there's some form of error if this is" Compiletest directives include `run-pass`.

## Important APIs/Data Structures
- foreign block `extern "C"`
- static item `static mut rust_dbg_static_mut: c_int`
- function `pub fn rust_dbg_static_mut_check_four()`
- function `unsafe fn static_bound(_: &'static c_int)`
- function `fn static_bound_set(a: &'static mut c_int)`
- function `unsafe fn run()`
- function `pub fn main()`
- ABI strings exercised: `C`
- import `use std::ffi::c_int`
- attributes include `#[link(name = "rust_test_helpers", kind = "static")]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(rust_dbg_static_mut, 3);`; `assert_eq!(rust_dbg_static_mut, 4);`; `assert_eq!(rust_dbg_static_mut, 5);`; `assert_eq!(rust_dbg_static_mut, 15);`; `assert_eq!(rust_dbg_static_mut, -3);`
- The file contains 3 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- imports `use std::ffi::c_int`
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 40 line(s), keeping the regression surface compact and reviewable.
