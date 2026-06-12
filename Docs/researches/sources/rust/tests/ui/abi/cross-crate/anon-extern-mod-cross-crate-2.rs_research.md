# Research: sources/rust/tests/ui/abi/cross-crate/anon-extern-mod-cross-crate-2.rs

## Purpose
This ABI UI test focuses on `anon extern mod cross crate 2`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `run-pass`, `aux-build:anon-extern-mod-cross-crate-1.rs`.

## Important APIs/Data Structures
- foreign block `extern crate anonexternmod;`
- function `pub fn main()`
- import `use anonexternmod::rust_get_test_int`
- crate dependency `extern crate anonexternmod`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.
- For extern/cross-crate cases, control crosses a Rust/foreign or auxiliary-crate boundary and then returns to a compact assertion or compile-time check.

## Dependencies
- compiletest directive `aux-build:anon-extern-mod-cross-crate-1.rs`
- declares `extern crate anonexternmod`
- imports `use anonexternmod::rust_get_test_int`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 12 line(s), keeping the regression surface compact and reviewable.
