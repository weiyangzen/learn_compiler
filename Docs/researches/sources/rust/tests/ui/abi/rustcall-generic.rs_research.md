# Research: sources/rust/tests/ui/abi/rustcall-generic.rs

## Purpose
This ABI UI test focuses on `rustcall generic`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[opt] compile-flags: -Zmir-opt-level=3" Compiletest directives include `revisions: normal opt`, `check-pass`.

## Important APIs/Data Structures
- function `extern "rust-call" fn foo<T: std::marker::Tuple>(_: T)`
- function `fn main()`
- ABI strings exercised: `rust-call`
- Feature gates used: `unboxed_closures`, `tuple_trait`
- attributes include `#![feature(unboxed_closures, tuple_trait)]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.

## Dependencies
- compiletest directive `revisions: normal opt`
- depends on target ABI lowering for `rust-call`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.

## Test/Build Signals
- Primary test signals: `revisions: normal opt`; `check-pass`
- Successful type checking/analysis is the key signal; the test need not produce an executable.
- The source has 12 line(s), keeping the regression surface compact and reviewable.
