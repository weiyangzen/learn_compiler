# Research: sources/rust/tests/ui/abi/extern/extern-crosscrate.rs

## Purpose
This ABI UI test focuses on `extern crosscrate`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `run-pass`, `aux-build:extern-crosscrate-source.rs`.

## Important APIs/Data Structures
- foreign block `extern crate externcallback;`
- function `fn fact(n: u64) -> u64`
- function `pub fn main()`
- crate dependency `extern crate externcallback`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `println!("n = {:?}", n);`; `println!("result = {}", result);`; `assert_eq!(result, 3628800);`
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.
- For extern/cross-crate cases, control crosses a Rust/foreign or auxiliary-crate boundary and then returns to a compact assertion or compile-time check.

## Dependencies
- compiletest directive `aux-build:extern-crosscrate-source.rs`
- declares `extern crate externcallback`

## Integration Points
- Integrates Rust codegen with external symbol declarations, linker-visible names, helper libraries, and ABI-specific argument/return marshalling.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 17 line(s), keeping the regression surface compact and reviewable.
