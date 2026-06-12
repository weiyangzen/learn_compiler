# Research: sources/rust/tests/ui/abi/numbers-arithmetic/i128-ffi.rs

## Purpose
This ABI UI test focuses on `i128 ffi`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "MSVC doesn't support 128 bit integers, and other Windows" "C compilers have very inconsistent views on how the ABI" Compiletest directives include `run-pass`, `ignore-windows`, `ignore-32bit`.

## Important APIs/Data Structures
- foreign block `extern "C"`
- function `fn identity(f: u128) -> u128`
- function `fn square(f: i128) -> i128`
- function `fn sub(f: i128, f: i128) -> i128`
- function `fn main()`
- ABI strings exercised: `C`
- attributes include `#[link(name = "rust_test_helpers", kind = "static")]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(b, b_out);`; `assert_eq!(b, a_square as u128);`; `assert_eq!(k, k_out);`
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `ignore-windows`
- compiletest directive `ignore-32bit`
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`; `ignore-windows`; `ignore-32bit`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 31 line(s), keeping the regression surface compact and reviewable.
