# Research: sources/rust/tests/ui/abi/explicit_repr_rust.rs

## Purpose
This ABI UI test focuses on `explicit_repr_rust`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `check-pass`.

## Important APIs/Data Structures
- struct `struct A`
- struct `struct B`
- struct `struct C`
- function `fn main()`
- attributes include `#[repr(Rust)]`, `#[repr(Rust, align(16))]`, `#[repr(Rust, packed)]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.

## Dependencies
- No external dependency is visible beyond the Rust compiler test harness and standard/core language items used directly in the file.

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- The main risk is overfitting to current diagnostic text or lowering behavior rather than the semantic property named by the test.

## Test/Build Signals
- Primary test signals: `check-pass`
- Successful type checking/analysis is the key signal; the test need not produce an executable.
- The source has 12 line(s), keeping the regression surface compact and reviewable.
