# Research: sources/rust/tests/ui/abi/segfault-no-out-of-stack.rs

## Purpose
This ABI UI test focuses on `segfault no out of stack`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `run-pass`, `needs-subprocess`, `compile-flags: -Zub-checks=no -Zmir-enable-passes=-CheckNull`, `ignore-fuchsia must translate zircon signal to SIGSEGV/SIGBUS, FIXME (#58590)`, `ignore-backends: gcc`.

## Important APIs/Data Structures
- foreign block `extern "C"`
- function `fn rust_get_null_ptr() -> *mut c_char`
- function `fn check_status(status: ExitStatus)`
- foreign block `extern crate libc;`
- function `fn main()`
- ABI strings exercised: `C`
- Feature gates used: `rustc_private`
- import `use std::env`
- import `use std::ffi::c_char`
- import `use std::process::{Command, ExitStatus}`
- import `use std::os::unix::process::ExitStatusExt`
- crate dependency `extern crate libc`
- attributes include `#![feature(rustc_private)]`, `#[link(name = "rust_test_helpers", kind = "static")]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert!(status.signal() == Some(libc::SIGSEGV) || status.signal() == Some(libc::SIGBUS));`; `assert!(!status.success());`; `println!("stdout: {}", stdout);`; `println!("stderr: {}", stderr);`; `println!("status: {}", segfault.status);`; `assert!(!stderr.contains("has overflowed its stack"));`
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `needs-subprocess`
- compiletest directive `compile-flags: -Zub-checks=no -Zmir-enable-passes=-CheckNull`
- compiletest directive `ignore-fuchsia must translate zircon signal to SIGSEGV/SIGBUS, FIXME (#58590)`
- compiletest directive `ignore-backends: gcc`
- declares `extern crate libc`
- imports `use std::env`
- imports `use std::ffi::c_char`
- imports `use std::process::{Command, ExitStatus}`
- imports `use std::os::unix::process::ExitStatusExt`
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`; `needs-subprocess`; `compile-flags: -Zub-checks=no -Zmir-enable-passes=-CheckNull`; `ignore-fuchsia must translate zircon signal to SIGSEGV/SIGBUS, FIXME (#58590)`; `ignore-backends: gcc`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 47 line(s), keeping the regression surface compact and reviewable.
