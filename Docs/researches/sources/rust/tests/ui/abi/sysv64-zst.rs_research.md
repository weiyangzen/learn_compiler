# Research: sources/rust/tests/ui/abi/sysv64-zst.rs

## Purpose
This ABI UI test focuses on `sysv64 zst`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `only-x86_64`, `normalize-stderr: "(abi|pref|unadjusted_abi_align): Align\([1-8] bytes\)" -> "$1: $$SOME_ALIGN"`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- function `extern "sysv64" fn pass_zst(_: ())`
- ABI strings exercised: `sysv64`
- Feature gates used: `rustc_attrs`
- attributes include `#![feature(rustc_attrs)]`, `#[rustc_abi(debug)]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 1 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `only-x86_64`
- depends on target ABI lowering for `sysv64`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `only-x86_64`
- Expected diagnostics are part of the pass condition (1 annotation(s) found).
- The source has 8 line(s), keeping the regression surface compact and reviewable.
