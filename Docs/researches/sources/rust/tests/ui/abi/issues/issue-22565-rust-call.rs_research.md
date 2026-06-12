# Research: sources/rust/tests/ui/abi/issues/issue-22565-rust-call.rs

## Purpose
This ABI UI test focuses on `issue 22565 rust call`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- function `extern "rust-call" fn b(_i: i32)`
- trait `trait Tr`
- function `extern "rust-call" fn a()`
- function `extern "rust-call" fn b()`
- struct `struct Foo`
- impl block `impl Foo`
- function `extern "rust-call" fn bar()`
- impl block `impl Tr for Foo`
- function `fn main()`
- ABI strings exercised: `rust-call`
- Feature gates used: `unboxed_closures`
- attributes include `#![feature(unboxed_closures)]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Negative flow is driven by 1 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- depends on target ABI lowering for `rust-call`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Expected diagnostics are part of the pass condition (1 annotation(s) found).
- The source has 35 line(s), keeping the regression surface compact and reviewable.
