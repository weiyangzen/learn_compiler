# Research: sources/rust/tests/ui/abi/large-byval-align.rs

## Purpose
This ABI UI test focuses on `large byval align`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `compile-flags: -Copt-level=0`, `only-x86_64`, `build-pass`, `ignore-backends: gcc`.

## Important APIs/Data Structures
- struct `pub struct A`
- function `pub extern "C" fn foo(x: A)`
- function `fn main()`
- ABI strings exercised: `C`
- attributes include `#[repr(align(536870912))]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.

## Dependencies
- compiletest directive `compile-flags: -Copt-level=0`
- compiletest directive `only-x86_64`
- compiletest directive `ignore-backends: gcc`
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.

## Test/Build Signals
- Primary test signals: `compile-flags: -Copt-level=0`; `only-x86_64`; `build-pass`; `ignore-backends: gcc`
- Successful code generation/linking is the key signal; runtime assertions may be absent by design.
- The source has 14 line(s), keeping the regression surface compact and reviewable.
