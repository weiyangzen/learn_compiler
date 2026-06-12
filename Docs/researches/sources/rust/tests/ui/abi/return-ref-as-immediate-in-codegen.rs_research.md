# Research: sources/rust/tests/ui/abi/return-ref-as-immediate-in-codegen.rs

## Purpose
This ABI UI test focuses on `return ref as immediate in codegen`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "Regression test for <https://github.com/rust-lang/rust/issues/38727>" Compiletest directives include `build-pass`.

## Important APIs/Data Structures
- enum `enum A`
- function `fn cmp() -> A`
- function `fn main()`
- attributes include `#[repr(u64)]`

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
- Primary test signals: `build-pass`
- Successful code generation/linking is the key signal; runtime assertions may be absent by design.
- The source has 14 line(s), keeping the regression surface compact and reviewable.
