# Research: sources/rust/tests/ui/abi/abi-typo-unstable.rs

## Purpose
This ABI UI test focuses on `abi typo unstable`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "rust-call is unstable and not enabled, so it should not be suggested as a fix" "[feature_enabled]~| HELP there's a similarly named valid ABI" Compiletest directives include `revisions: feature_disabled feature_enabled`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- function `extern "rust-cull" fn rust_call(_: ())`
- function `fn main()`
- ABI strings exercised: `rust-cull`
- attributes include `#![cfg_attr(feature_enabled, feature(unboxed_closures))]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Negative flow is driven by 1 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `revisions: feature_disabled feature_enabled`
- depends on target ABI lowering for `rust-cull`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `revisions: feature_disabled feature_enabled`
- Expected diagnostics are part of the pass condition (1 annotation(s) found).
- The source has 11 line(s), keeping the regression surface compact and reviewable.
