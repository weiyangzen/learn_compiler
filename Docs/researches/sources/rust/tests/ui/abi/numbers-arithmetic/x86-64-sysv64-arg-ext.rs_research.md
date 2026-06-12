# Research: sources/rust/tests/ui/abi/numbers-arithmetic/x86-64-sysv64-arg-ext.rs

## Purpose
This ABI UI test focuses on `x86 64 sysv64 arg ext`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[apple] only-apple" "[other] ignore-apple" Compiletest directives include `only-x86_64`, `revisions: apple other`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- function `pub extern "sysv64" fn i8(x: i8) -> i8`
- function `pub extern "sysv64" fn u8(x: u8) -> u8`
- function `pub extern "sysv64" fn i16(x: i16) -> i16`
- function `pub extern "sysv64" fn u16(x: u16) -> u16`
- function `pub extern "sysv64" fn i32(x: i32) -> i32`
- function `pub extern "sysv64" fn u32(x: u32) -> u32`
- ABI strings exercised: `sysv64`
- Feature gates used: `rustc_attrs`
- attributes include `#![feature(rustc_attrs)]`, `#[rustc_abi(debug)]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 6 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `only-x86_64`
- compiletest directive `revisions: apple other`
- depends on target ABI lowering for `sysv64`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `only-x86_64`; `revisions: apple other`
- Expected diagnostics are part of the pass condition (6 annotation(s) found).
- The source has 46 line(s), keeping the regression surface compact and reviewable.
