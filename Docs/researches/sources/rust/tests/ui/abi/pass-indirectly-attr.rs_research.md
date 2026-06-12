# Research: sources/rust/tests/ui/abi/pass-indirectly-attr.rs

## Purpose
This ABI UI test focuses on `pass indirectly attr`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `normalize-stderr: "randomization_seed: \d+" -> "randomization_seed: $$SEED"`, `ignore-backends: gcc`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- struct `pub struct Type`
- function `pub extern "C" fn extern_c(_: Type)`
- function `pub extern "Rust" fn extern_rust(_: Type)`
- struct `struct Inner`
- struct `struct Wrapper`
- ABI strings exercised: `C`, `Rust`
- Feature gates used: `rustc_attrs`, `no_core`
- import `use minicore::*`
- crate dependency `extern crate minicore`
- attributes include `#![feature(rustc_attrs)]`, `#![feature(no_core)]`, `#[repr(C)]`, `#[rustc_pass_indirectly_in_non_rustic_abis]`, `#[rustc_abi(debug)]`, `#[repr(transparent)]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 8 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `ignore-backends: gcc`
- declares `extern crate minicore`
- imports `use minicore::*`
- depends on target ABI lowering for `C`, `Rust`
- uses `#![no_std]`, so it depends on explicit core/lang-item, allocator, or panic-handler setup in the test crate

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (8 annotation(s) found).
- The source has 38 line(s), keeping the regression surface compact and reviewable.
