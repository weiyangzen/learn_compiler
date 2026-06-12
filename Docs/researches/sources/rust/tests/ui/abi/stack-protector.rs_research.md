# Research: sources/rust/tests/ui/abi/stack-protector.rs

## Purpose
This ABI UI test focuses on `stack protector`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[ssp] compile-flags: -Z stack-protector=all" "The test is initially run without arguments. Start the process again," Compiletest directives include `run-pass`, `only-x86_64-unknown-linux-gnu`, `revisions: ssp no-ssp`, `compile-flags: -C opt-level=2`, `compile-flags: -g`, `ignore-backends: gcc`.

## Important APIs/Data Structures
- function `fn main()`
- function `fn vulnerable_function()`
- function `unsafe fn fill(addr: *mut usize, val: usize, count: usize)`
- function `fn malicious_code()`
- foreign block `extern "C"`
- function `fn write(fd: i32, buf: *const u8, count: usize) -> isize`
- function `fn _exit(status: i32) -> !`
- function `fn assert_stack_smash_prevented(cmd: &mut Command)`
- function `fn assert_stack_smashed(cmd: &mut Command)`
- function `fn run(cmd: &mut Command) -> (ExitStatus, String, String)`
- ABI strings exercised: `C`
- import `use std::env`
- import `use std::process::{Command, ExitStatus}`
- attributes include `#[inline(never)]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `panic!("TEST BUG: stack smash unsuccessful");`; `std::hint::black_box(stackaddr);`; `// e.g. both println!() and std::process::exit() segfaults if called. We`; `write(1, &msg as *const u8, msg.len());`; `fn write(fd: i32, buf: *const u8, count: usize) -> isize;`; `assert!(!status.success());`; `assert!(stdout.is_empty());`
- The file contains 3 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `only-x86_64-unknown-linux-gnu`
- compiletest directive `revisions: ssp no-ssp`
- compiletest directive `compile-flags: -C opt-level=2`
- compiletest directive `compile-flags: -g`
- compiletest directive `ignore-backends: gcc`
- imports `use std::env`
- imports `use std::process::{Command, ExitStatus}`
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`; `only-x86_64-unknown-linux-gnu`; `revisions: ssp no-ssp`; `compile-flags: -C opt-level=2`; `compile-flags: -g`; `ignore-backends: gcc`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 104 line(s), keeping the regression surface compact and reviewable.
