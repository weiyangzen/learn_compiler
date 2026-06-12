# Research: sources/rust/tests/ui/abi/extern/extern-call-direct.rs

## Purpose
This ABI UI test focuses on `extern call direct`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "Test direct calls to extern fns." Compiletest directives include `run-pass`.

## Important APIs/Data Structures
- function `extern "C" fn f(x: usize) -> usize`
- function `pub fn main()`
- ABI strings exercised: `C`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(x, 44);`
- For extern/cross-crate cases, control crosses a Rust/foreign or auxiliary-crate boundary and then returns to a compact assertion or compile-time check.

## Dependencies
- depends on target ABI lowering for `C`

## Integration Points
- Integrates Rust codegen with external symbol declarations, linker-visible names, helper libraries, and ABI-specific argument/return marshalling.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.

## Test/Build Signals
- Primary test signals: `run-pass`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 10 line(s), keeping the regression surface compact and reviewable.
