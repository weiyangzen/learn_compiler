# Research: sources/rust/tests/ui/abi/stack-probes.rs

## Purpose
This ABI UI test focuses on `stack probes`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[aarch64] only-aarch64" "[x32] only-x86" Compiletest directives include `revisions: aarch64 x32 x64`, `run-pass`, `needs-subprocess`, `ignore-fuchsia no exception handler registered for segfault`, `ignore-nto Crash analysis impossible at SIGSEGV in QNX Neutrino`, `ignore-ios Stack probes are enabled, but the SIGSEGV handler isn't`, `ignore-tvos Stack probes are enabled, but the SIGSEGV handler isn't`.

## Important APIs/Data Structures
- foreign block `extern "C"`
- function `fn black_box(u: u64)`
- function `fn main()`
- function `fn recurse(array: &MaybeUninit<[u64`
- function `fn overflow_recurse()`
- function `fn overflow_frame()`
- const item `const STACK_SIZE: usize`
- function `fn assert_overflow(cmd: &mut Command)`
- ABI strings exercised: `C`
- import `use std::env`
- import `use std::mem::MaybeUninit`
- import `use std::process::Command`
- import `use std::thread`
- attributes include `#[link(name = "rust_test_helpers", kind = "static")]`, `#[link_name = "rust_dbg_extern_identity_u64"]`, `#[inline(never)]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `fn black_box(u: u64);`; `_ => panic!(),`; `black_box(array.as_ptr() as u64);`; `black_box(local.as_ptr() as u64);`; `assert!(!output.status.success());`; `println!("status: {}", output.status);`; `println!("stdout: {}", stdout);`
- The file contains 2 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `revisions: aarch64 x32 x64`
- compiletest directive `needs-subprocess`
- compiletest directive `ignore-fuchsia no exception handler registered for segfault`
- compiletest directive `ignore-nto Crash analysis impossible at SIGSEGV in QNX Neutrino`
- compiletest directive `ignore-ios Stack probes are enabled, but the SIGSEGV handler isn't`
- compiletest directive `ignore-tvos Stack probes are enabled, but the SIGSEGV handler isn't`
- compiletest directive `ignore-watchos Stack probes are enabled, but the SIGSEGV handler isn't`
- compiletest directive `ignore-visionos Stack probes are enabled, but the SIGSEGV handler isn't`
- compiletest directive `ignore-backends: gcc`
- imports `use std::env`
- imports `use std::mem::MaybeUninit`
- imports `use std::process::Command`
- imports `use std::thread`
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `revisions: aarch64 x32 x64`; `run-pass`; `needs-subprocess`; `ignore-fuchsia no exception handler registered for segfault`; `ignore-nto Crash analysis impossible at SIGSEGV in QNX Neutrino`; `ignore-ios Stack probes are enabled, but the SIGSEGV handler isn't`; `ignore-tvos Stack probes are enabled, but the SIGSEGV handler isn't`; `ignore-watchos Stack probes are enabled, but the SIGSEGV handler isn't`; `ignore-visionos Stack probes are enabled, but the SIGSEGV handler isn't`; `ignore-backends: gcc`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 87 line(s), keeping the regression surface compact and reviewable.
