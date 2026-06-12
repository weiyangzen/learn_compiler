# Research: sources/rust/tests/ui/abi/foreign/foreign-dupe.rs

## Purpose
This ABI UI test focuses on `foreign dupe`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "Check that we can still call duplicated extern (imported) functions" "which were declared in another crate. See issues #32740 and #32783." Compiletest directives include `run-pass`, `aux-build:foreign_lib.rs`.

## Important APIs/Data Structures
- foreign block `extern crate foreign_lib;`
- function `pub fn main()`
- crate dependency `extern crate foreign_lib`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(x, foreign_lib::rustrt2::rust_get_test_int());`; `assert_eq!(x as *const u8, foreign_lib::rustrt3::rust_get_test_int());`
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.
- For extern/cross-crate cases, control crosses a Rust/foreign or auxiliary-crate boundary and then returns to a compact assertion or compile-time check.

## Dependencies
- compiletest directive `aux-build:foreign_lib.rs`
- declares `extern crate foreign_lib`

## Integration Points
- Integrates Rust codegen with external symbol declarations, linker-visible names, helper libraries, and ABI-specific argument/return marshalling.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 15 line(s), keeping the regression surface compact and reviewable.
