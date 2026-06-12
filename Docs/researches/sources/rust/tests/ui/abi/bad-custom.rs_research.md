# Research: sources/rust/tests/ui/abi/bad-custom.rs

## Purpose
This ABI UI test focuses on `bad custom`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `edition: 2021`, `needs-asm-support`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- function `extern "custom" fn must_be_unsafe(a: i64) -> i64`
- function `unsafe extern "custom" fn no_parameters(a: i64)`
- function `unsafe extern "custom" fn no_return_type() -> i64`
- function `unsafe extern "custom" fn double(a: i64) -> i64`
- struct `struct Thing`
- impl block `impl Thing`
- function `unsafe extern "custom" fn is_even(self) -> bool`
- trait `trait BitwiseNot`
- function `unsafe extern "custom" fn bitwise_not(a: i64) -> i64`
- impl block `impl BitwiseNot for Thing {}`
- trait `trait Negate`
- function `extern "custom" fn negate(a: i64) -> i64`
- ABI strings exercised: `custom`
- Feature gates used: `abi_custom`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(double(21), 42);`; `assert_eq!(unsafe { increment(41) }, 42);`; `assert!(Thing(41).is_even());`; `assert_eq!(Thing::bitwise_not(42), !42);`
- Negative flow is driven by 10 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.
- The file contains 25 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `edition: 2021`
- compiletest directive `needs-asm-support`
- depends on target ABI lowering for `custom`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `needs-asm-support`
- Expected diagnostics are part of the pass condition (10 annotation(s) found).
- The source has 121 line(s), keeping the regression surface compact and reviewable.
