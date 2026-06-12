# Research: sources/rust/tests/ui/abi/c-zst.rs

## Purpose
This ABI UI test focuses on `c zst`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[aarch64-darwin] compile-flags: --target aarch64-apple-darwin" "[aarch64-darwin] needs-llvm-components: aarch64" Compiletest directives include `normalize-stderr: "(abi|pref|unadjusted_abi_align): Align\([1-8] bytes\)" -> "$1: $$SOME_ALIGN"`, `revisions: aarch64-darwin`, `revisions: x86_64-linux`, `revisions: powerpc-linux`, `revisions: s390x-linux`, `revisions: sparc64-linux`, `revisions: x86_64-pc-windows-gnu`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern "C" fn((), i32, i32);`
- foreign block `extern "C" fn(i32, (), i32);`
- foreign block `extern crate minicore;`
- function `extern "C" fn pass_zst(_: ())`
- ABI strings exercised: `C`
- Feature gates used: `no_core`, `rustc_attrs`
- import `use minicore::*`
- crate dependency `extern crate minicore`
- attributes include `#![feature(no_core, rustc_attrs)]`, `#[rustc_abi(debug)]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 1 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `revisions: aarch64-darwin`
- compiletest directive `revisions: x86_64-linux`
- compiletest directive `revisions: powerpc-linux`
- compiletest directive `revisions: s390x-linux`
- compiletest directive `revisions: sparc64-linux`
- compiletest directive `revisions: x86_64-pc-windows-gnu`
- compiletest directive `ignore-backends: gcc`
- declares `extern crate minicore`
- imports `use minicore::*`
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `revisions: aarch64-darwin`; `revisions: x86_64-linux`; `revisions: powerpc-linux`; `revisions: s390x-linux`; `revisions: sparc64-linux`; `revisions: x86_64-pc-windows-gnu`; `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (1 annotation(s) found).
- The source has 65 line(s), keeping the regression surface compact and reviewable.
