# Research: sources/rust/tests/ui/abi/x86stdcall2.rs

## Purpose
This ABI UI test focuses on `x86stdcall2`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `run-pass`, `only-windows`.

## Important APIs/Data Structures
- type alias `pub type HANDLE`
- type alias `pub type DWORD`
- type alias `pub type SIZE_T`
- type alias `pub type LPVOID`
- type alias `pub type BOOL`
- foreign block `extern "system"`
- function `pub fn GetProcessHeap() -> HANDLE`
- function `pub fn HeapAlloc(hHeap: HANDLE, dwFlags: DWORD, dwBytes: SIZE_T) -> LPVOID`
- function `pub fn HeapFree(hHeap: HANDLE, dwFlags: DWORD, lpMem: LPVOID) -> BOOL`
- function `pub fn main()`
- ABI strings exercised: `system`
- import `use super::{BOOL, DWORD, HANDLE, LPVOID, SIZE_T}`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert!(mem != 0);`; `assert!(res != 0);`
- The file contains 3 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `only-windows`
- imports `use super::{BOOL, DWORD, HANDLE, LPVOID, SIZE_T}`
- depends on target ABI lowering for `system`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`; `only-windows`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 27 line(s), keeping the regression surface compact and reviewable.
