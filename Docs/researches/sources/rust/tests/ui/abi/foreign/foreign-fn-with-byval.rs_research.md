# Research: sources/rust/tests/ui/abi/foreign/foreign-fn-with-byval.rs

## Purpose
This ABI UI test focuses on `foreign fn with byval`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `run-pass`.

## Important APIs/Data Structures
- struct `pub struct S`
- foreign block `extern "C"`
- function `pub fn get_x(x: S) -> u64`
- function `pub fn get_y(x: S) -> u64`
- function `pub fn get_z(x: S) -> u64`
- function `fn indirect_call(func: unsafe extern "C" fn(s: S) -> u64, s: S) -> u64`
- function `fn main()`
- ABI strings exercised: `C`
- attributes include `#[derive(Copy, Clone)]`, `#[link(name = "rust_test_helpers", kind = "static")]`, `#[inline(never)]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(s.x, indirect_call(get_x, s));`; `assert_eq!(s.y, indirect_call(get_y, s));`; `assert_eq!(s.z, indirect_call(get_z, s));`
- The file contains 2 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.
- For extern/cross-crate cases, control crosses a Rust/foreign or auxiliary-crate boundary and then returns to a compact assertion or compile-time check.

## Dependencies
- depends on target ABI lowering for `C`

## Integration Points
- Integrates Rust codegen with external symbol declarations, linker-visible names, helper libraries, and ABI-specific argument/return marshalling.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 28 line(s), keeping the regression surface compact and reviewable.
