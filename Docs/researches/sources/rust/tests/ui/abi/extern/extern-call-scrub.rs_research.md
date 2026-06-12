# Research: sources/rust/tests/ui/abi/extern/extern-call-scrub.rs

## Purpose
This ABI UI test focuses on `extern call scrub`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "This time we're testing repeatedly going up and down both stacks to" "make sure the stack pointers are maintained properly in both" Compiletest directives include `run-pass`, `needs-threads`.

## Important APIs/Data Structures
- foreign block `extern "C"`
- function `pub fn rust_dbg_call(`
- function `extern "C" fn cb(data: u64) -> u64`
- function `fn count(n: u64) -> u64`
- function `pub fn main()`
- ABI strings exercised: `C`
- import `use std::thread`
- attributes include `#[link(name = "rust_test_helpers", kind = "static")]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `println!("n = {}", n);`; `println!("result = {}", result);`; `assert_eq!(result, 2048);`
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.
- For extern/cross-crate cases, control crosses a Rust/foreign or auxiliary-crate boundary and then returns to a compact assertion or compile-time check.

## Dependencies
- compiletest directive `needs-threads`
- imports `use std::thread`
- depends on target ABI lowering for `C`

## Integration Points
- Integrates Rust codegen with external symbol declarations, linker-visible names, helper libraries, and ABI-specific argument/return marshalling.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`; `needs-threads`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 37 line(s), keeping the regression surface compact and reviewable.
