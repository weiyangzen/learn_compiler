# Research: sources/rust/tests/ui/abi/custom.rs

## Purpose
This ABI UI test focuses on `custom`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "Test that `extern "custom"` functions can be called from assembly, and defined using a naked" "function, and `global_asm!` with an `extern "custom"` block." Compiletest directives include `run-pass`, `only-x86_64`.

## Important APIs/Data Structures
- function `unsafe extern "custom" fn double()`
- foreign block `unsafe extern "custom"`
- function `fn increment()`
- struct `struct Thing`
- impl block `impl Thing`
- function `unsafe extern "custom" fn is_even()`
- trait `trait BitwiseNot`
- function `unsafe extern "custom" fn bitwise_not()`
- impl block `impl BitwiseNot for Thing {}`
- function `unsafe extern "C" fn const_generic<const N: u64>()`
- const item `const N,`
- function `pub fn main()`
- ABI strings exercised: `custom`, `C`
- Feature gates used: `abi_custom`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(x, 42);`; `assert!(x != 0);`; `assert_eq!(x, !42);`; `assert_eq!(caller(double, 2), 4);`; `assert_eq!(x, 84);`
- The file contains 17 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `only-x86_64`
- imports `use std::arch::{asm, global_asm, naked_asm}`
- depends on target ABI lowering for `custom`, `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`; `only-x86_64`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 88 line(s), keeping the regression surface compact and reviewable.
