# Research: sources/rust/tests/ui/abi/unsupported-abi-transmute.rs

## Purpose
This ABI UI test focuses on `unsupported abi transmute`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "Check we error before unsupported ABIs reach codegen stages." Compiletest directives include `edition: 2018`, `compile-flags: --crate-type=lib`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- function `fn anything()`
- ABI strings exercised: `rust-invalid`
- Feature gates used: `rustc_attrs`
- import `use core::mem`
- attributes include `#![feature(rustc_attrs)]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 1 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `edition: 2018`
- compiletest directive `compile-flags: --crate-type=lib`
- imports `use core::mem`
- depends on target ABI lowering for `rust-invalid`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `compile-flags: --crate-type=lib`
- Expected diagnostics are part of the pass condition (1 annotation(s) found).
- The source has 12 line(s), keeping the regression surface compact and reviewable.
