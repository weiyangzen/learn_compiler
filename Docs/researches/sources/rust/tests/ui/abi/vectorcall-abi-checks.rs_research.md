# Research: sources/rust/tests/ui/abi/vectorcall-abi-checks.rs

## Purpose
This ABI UI test focuses on `vectorcall abi checks`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `compile-flags: --crate-type=rlib --target=i586-unknown-linux-gnu -C target-feature=-sse,-sse2`, `needs-llvm-components: x86`, `ignore-backends: gcc`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- function `pub extern "vectorcall" fn f()`
- function `pub fn call_site()`
- ABI strings exercised: `vectorcall`
- Feature gates used: `no_core`, `abi_vectorcall`
- import `use minicore::*`
- crate dependency `extern crate minicore`
- attributes include `#![feature(no_core, abi_vectorcall)]`, `#[no_mangle]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 1 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `compile-flags: --crate-type=rlib --target=i586-unknown-linux-gnu -C target-feature=-sse,-sse2`
- compiletest directive `needs-llvm-components: x86`
- compiletest directive `ignore-backends: gcc`
- declares `extern crate minicore`
- imports `use minicore::*`
- depends on target ABI lowering for `vectorcall`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `compile-flags: --crate-type=rlib --target=i586-unknown-linux-gnu -C target-feature=-sse,-sse2`; `needs-llvm-components: x86`; `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (1 annotation(s) found).
- The source has 21 line(s), keeping the regression surface compact and reviewable.
