# Research: sources/rust/tests/ui/abi/extern-c-two-doubles-x86_64-5754.rs

## Purpose
This ABI UI test focuses on `extern c two doubles x86_64 5754`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "https://github.com/rust-lang/rust/issues/5754" Compiletest directives include `build-pass`.

## Important APIs/Data Structures
- struct `struct TwoDoubles`
- foreign block `extern "C"`
- function `fn rust_dbg_extern_identity_TwoDoubles(arg1: TwoDoubles) -> TwoDoubles`
- function `pub fn main()`
- ABI strings exercised: `C`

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
- Primary test signals: `build-pass`
- Successful code generation/linking is the key signal; runtime assertions may be absent by design.
- The source has 15 line(s), keeping the regression surface compact and reviewable.
