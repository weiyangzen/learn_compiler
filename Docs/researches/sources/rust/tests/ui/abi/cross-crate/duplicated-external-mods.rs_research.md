# Research: sources/rust/tests/ui/abi/cross-crate/duplicated-external-mods.rs

## Purpose
This ABI UI test focuses on `duplicated external mods`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `run-pass`, `aux-build:anon-extern-mod-cross-crate-1.rs`.

## Important APIs/Data Structures
- foreign block `extern crate anonexternmod;`
- function `pub fn main()`
- crate dependency `extern crate anonexternmod`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- For extern/cross-crate cases, control crosses a Rust/foreign or auxiliary-crate boundary and then returns to a compact assertion or compile-time check.

## Dependencies
- compiletest directive `aux-build:anon-extern-mod-cross-crate-1.rs`
- declares `extern crate anonexternmod`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- The main risk is overfitting to current diagnostic text or lowering behavior rather than the semantic property named by the test.

## Test/Build Signals
- Primary test signals: `run-pass`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 7 line(s), keeping the regression surface compact and reviewable.
