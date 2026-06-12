# Research: sources/rust/tests/ui/abi/foreign/auxiliary/foreign_lib.rs

## Purpose
This ABI UI test focuses on `foreign_lib`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "The point of this test is to ensure that we don't ICE or trigger LLVM asserts when importing" "the same symbol with different types. This is not really possible to test portably; there is"

## Important APIs/Data Structures
- foreign block `extern "C"`
- function `pub fn rust_get_test_int() -> isize`
- function `pub fn rust_get_test_int() -> *const u8`
- function `pub fn local_uses()`
- ABI strings exercised: `C`
- attributes include `#[link(name = "rust_test_helpers", kind = "static")]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Important assertion/call sites include `assert_eq!(x, rustrt2::rust_get_test_int());`; `assert_eq!(x as *const u8, rustrt3::rust_get_test_int());`
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.
- For extern/cross-crate cases, control crosses a Rust/foreign or auxiliary-crate boundary and then returns to a compact assertion or compile-time check.

## Dependencies
- depends on target ABI lowering for `C`

## Integration Points
- Integrates Rust codegen with external symbol declarations, linker-visible names, helper libraries, and ABI-specific argument/return marshalling.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Compiletest stderr matching or ordinary compile success/failure is the key signal, depending on inline annotations and default UI-test behavior.
- The source has 37 line(s), keeping the regression surface compact and reviewable.
