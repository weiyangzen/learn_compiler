# Research: sources/rust/tests/ui/abi/extern/extern-pass-empty.rs

## Purpose
This ABI UI test focuses on `extern pass empty`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "Test a foreign function that accepts empty struct." Compiletest directives include `run-pass`, `ignore-msvc`, `ignore-emscripten emcc asserts on an empty struct as an argument`.

## Important APIs/Data Structures
- struct `struct TwoU8s`
- struct `struct ManyInts`
- struct `struct Empty`
- foreign block `extern "C"`
- function `fn rust_dbg_extern_empty_struct(v1: ManyInts, e: Empty, v2: ManyInts)`
- function `pub fn main()`
- ABI strings exercised: `C`
- attributes include `#[repr(C)]`, `#[link(name = "rust_test_helpers", kind = "static")]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.
- For extern/cross-crate cases, control crosses a Rust/foreign or auxiliary-crate boundary and then returns to a compact assertion or compile-time check.

## Dependencies
- compiletest directive `ignore-msvc`
- compiletest directive `ignore-emscripten emcc asserts on an empty struct as an argument`
- depends on target ABI lowering for `C`

## Integration Points
- Integrates Rust codegen with external symbol declarations, linker-visible names, helper libraries, and ABI-specific argument/return marshalling.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`; `ignore-msvc`; `ignore-emscripten emcc asserts on an empty struct as an argument`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 54 line(s), keeping the regression surface compact and reviewable.
