# Research: sources/rust/tests/ui/abi/s390x-softfloat-gate.rs

## Purpose
This ABI UI test focuses on `s390x softfloat gate`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "assembly-output: emit-asm" "we expect the build to fail in the feature" Compiletest directives include `revisions: disable-softfloat enable-softfloat`, `assembly-output: emit-asm`, `compile-flags: -Copt-level=3 --crate-type=lib`, `build-pass`, `ignore-backends: gcc`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- foreign block `extern "C"`
- function `fn extern_func(value: f64) -> f64`
- function `extern "C" fn test_softfloat() -> f64`
- ABI strings exercised: `C`
- Feature gates used: `no_core`, `lang_items`
- import `use minicore::*`
- crate dependency `extern crate minicore`
- attributes include `#![feature(no_core, lang_items)]`, `#[no_mangle]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 3 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `revisions: disable-softfloat enable-softfloat`
- compiletest directive `compile-flags: -Copt-level=3 --crate-type=lib`
- compiletest directive `ignore-backends: gcc`
- declares `extern crate minicore`
- imports `use minicore::*`
- depends on target ABI lowering for `C`
- uses `#![no_std]`, so it depends on explicit core/lang-item, allocator, or panic-handler setup in the test crate

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `revisions: disable-softfloat enable-softfloat`; `compile-flags: -Copt-level=3 --crate-type=lib`; `build-pass`; `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (3 annotation(s) found).
- The source has 38 line(s), keeping the regression surface compact and reviewable.
