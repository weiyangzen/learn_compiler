# Research: sources/rust/tests/ui/abi/abi-sysv64-register-usage.rs

## Purpose
This ABI UI test focuses on `abi sysv64 register usage`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "Checks if the correct registers are being used to pass arguments" "when the sysv64 ABI is specified." Compiletest directives include `run-pass`, `ignore-android`, `ignore-arm`, `ignore-aarch64`, `needs-asm-support`, `ignore-backends: gcc`.

## Important APIs/Data Structures
- function `pub extern "sysv64" fn all_the_registers(`
- struct `pub struct LargeStruct`
- function `pub extern "sysv64" fn large_struct_by_val(mut foo: LargeStruct) -> LargeStruct`
- function `pub fn main()`
- ABI strings exercised: `sysv64`
- import `use std::arch::asm`
- attributes include `#[derive(PartialEq, Eq, Debug)]`, `#[inline(never)]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(rdi, 1);`; `assert_eq!(rsi, 2);`; `assert_eq!(rdx, 3);`; `assert_eq!(rcx, 4);`; `assert_eq!(r8, 5);`; `assert_eq!(r9, 6);`; `assert_eq!(xmm0, 1.0f32);`
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `ignore-android`
- compiletest directive `ignore-arm`
- compiletest directive `ignore-aarch64`
- compiletest directive `needs-asm-support`
- compiletest directive `ignore-backends: gcc`
- imports `use std::arch::asm`
- depends on target ABI lowering for `sysv64`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`; `ignore-android`; `ignore-arm`; `ignore-aarch64`; `needs-asm-support`; `ignore-backends: gcc`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 108 line(s), keeping the regression surface compact and reviewable.
