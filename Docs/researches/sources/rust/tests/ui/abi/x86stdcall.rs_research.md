# Research: sources/rust/tests/ui/abi/x86stdcall.rs

## Purpose
This ABI UI test focuses on `x86stdcall`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "GetLastError doesn't seem to work with stack switching" Compiletest directives include `run-pass`, `only-windows`, `ignore-backends: gcc`.

## Important APIs/Data Structures
- foreign block `extern "system"`
- function `pub fn SetLastError(err: usize)`
- function `pub fn GetLastError() -> usize`
- function `pub fn main()`
- ABI strings exercised: `system`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `println!("actual = {}", actual);`; `assert_eq!(expected, actual);`
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `only-windows`
- compiletest directive `ignore-backends: gcc`
- depends on target ABI lowering for `system`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`; `only-windows`; `ignore-backends: gcc`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 23 line(s), keeping the regression surface compact and reviewable.
