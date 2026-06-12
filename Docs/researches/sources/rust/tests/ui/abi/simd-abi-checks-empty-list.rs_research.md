# Research: sources/rust/tests/ui/abi/simd-abi-checks-empty-list.rs

## Purpose
This ABI UI test focuses on `simd abi checks empty list`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "At the time of writing, the list of "which target feature enables which vector size" is empty" "for SPARC. Ensure that this leads to all vector sizes causing an error." Compiletest directives include `needs-llvm-components: sparc`, `compile-flags: --target=sparc-unknown-none-elf --crate-type=rlib`, `ignore-backends: gcc`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- struct `pub struct SimdVec`
- function `pub extern "C" fn pass_by_vec(_: SimdVec)`
- ABI strings exercised: `C`
- Feature gates used: `no_core`, `repr_simd`
- import `use minicore::*`
- crate dependency `extern crate minicore`
- attributes include `#![feature(no_core, repr_simd)]`, `#[repr(simd)]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 1 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `needs-llvm-components: sparc`
- compiletest directive `compile-flags: --target=sparc-unknown-none-elf --crate-type=rlib`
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
- Primary test signals: `needs-llvm-components: sparc`; `compile-flags: --target=sparc-unknown-none-elf --crate-type=rlib`; `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (1 annotation(s) found).
- The source has 19 line(s), keeping the regression surface compact and reviewable.
