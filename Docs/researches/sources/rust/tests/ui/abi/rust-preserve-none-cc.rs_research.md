# Research: sources/rust/tests/ui/abi/rust-preserve-none-cc.rs

## Purpose
This ABI UI test focuses on `rust preserve none cc`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `run-pass`, `needs-unwind`.

## Important APIs/Data Structures
- struct `struct CrateOf<'a>`
- function `extern "rust-preserve-none" fn oven_explosion()`
- function `fn bite_into(yummy: u64) -> u64`
- function `extern "rust-preserve-none" fn lotsa_apples(`
- function `fn main()`
- ABI strings exercised: `rust-preserve-none`
- Feature gates used: `rust_preserve_none_cc`
- attributes include `#![feature(rust_preserve_none_cc)]`, `#[inline(never)]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `panic!("bad time");`; `let did_it_actually = std::panic::catch_unwind(move || {`; `assert!(did_it_actually.is_err());`; `assert_eq!(honeycrisp, 220);`; `assert_eq!(gala, 140);`; `assert_eq!(fuji, 210.54201234);`; `assert_eq!(granny_smith, &[180, 210]);`

## Dependencies
- compiletest directive `needs-unwind`
- depends on target ABI lowering for `rust-preserve-none`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.

## Test/Build Signals
- Primary test signals: `run-pass`; `needs-unwind`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 67 line(s), keeping the regression surface compact and reviewable.
