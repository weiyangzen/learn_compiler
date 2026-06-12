# Research: sources/rust/tests/ui/abi/rust-cold-works-with-rustic-args.rs

## Purpose
This ABI UI test focuses on `rust cold works with rustic args`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "We used to not handle all "rustic" ABIs in a (relatively) uniform way," "so we failed to fix up arguments for actually passing through the ABI..." Compiletest directives include `build-pass`, `compile-flags: -Clink-dead-code=true`.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- function `pub extern "rust-cold" fn foo(_: [usize`
- ABI strings exercised: `rust-cold`
- Feature gates used: `rust_cold_cc`, `no_core`
- import `use minicore::*`
- crate dependency `extern crate minicore`
- attributes include `#![feature(rust_cold_cc)]`, `#![feature(no_core)]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.

## Dependencies
- compiletest directive `compile-flags: -Clink-dead-code=true`
- declares `extern crate minicore`
- imports `use minicore::*`
- depends on target ABI lowering for `rust-cold`
- uses `#![no_std]`, so it depends on explicit core/lang-item, allocator, or panic-handler setup in the test crate

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.

## Test/Build Signals
- Primary test signals: `build-pass`; `compile-flags: -Clink-dead-code=true`
- Successful code generation/linking is the key signal; runtime assertions may be absent by design.
- The source has 15 line(s), keeping the regression surface compact and reviewable.
