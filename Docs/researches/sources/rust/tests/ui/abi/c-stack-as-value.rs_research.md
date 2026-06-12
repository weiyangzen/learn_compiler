# Research: sources/rust/tests/ui/abi/c-stack-as-value.rs

## Purpose
This ABI UI test focuses on `c stack as value`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `run-pass`.

## Important APIs/Data Structures
- foreign block `extern "C"`
- function `pub fn rust_get_test_int() -> isize`
- function `pub fn main()`
- ABI strings exercised: `C`
- attributes include `#[link(name = "rust_test_helpers", kind = "static")]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.

## Dependencies
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.

## Test/Build Signals
- Primary test signals: `run-pass`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 12 line(s), keeping the regression surface compact and reviewable.
