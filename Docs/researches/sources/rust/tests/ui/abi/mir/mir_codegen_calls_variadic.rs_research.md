# Research: sources/rust/tests/ui/abi/mir/mir_codegen_calls_variadic.rs

## Purpose
This ABI UI test focuses on `mir_codegen_calls_variadic`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `run-pass`.

## Important APIs/Data Structures
- foreign block `extern "C"`
- function `fn rust_interesting_average(_: i64, ...) -> f64`
- function `fn test<T, U>(a: i64, b: i64, c: i64, d: i64, e: i64, f: T, g: U) -> i64`
- function `fn main()`
- ABI strings exercised: `C`
- attributes include `#[link(name = "rust_test_helpers", kind = "static")]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(test(10, 20, 30, 40, 50, 60_i64, 60.0_f64), 70);`
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 18 line(s), keeping the regression surface compact and reviewable.
