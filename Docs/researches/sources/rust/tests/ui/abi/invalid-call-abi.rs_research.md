# Research: sources/rust/tests/ui/abi/invalid-call-abi.rs

## Purpose
This ABI UI test focuses on `invalid call abi`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "Tests the `"rustc-invalid"` ABI, which is never canonizable." Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- const item `const extern "rust-invalid" fn foo() {`
- function `fn main()`
- ABI strings exercised: `rust-invalid`
- Feature gates used: `rustc_attrs`
- attributes include `#![feature(rustc_attrs)]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `panic!()`
- Negative flow is driven by 1 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- depends on target ABI lowering for `rust-invalid`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Expected diagnostics are part of the pass condition (1 annotation(s) found).
- The source has 12 line(s), keeping the regression surface compact and reviewable.
