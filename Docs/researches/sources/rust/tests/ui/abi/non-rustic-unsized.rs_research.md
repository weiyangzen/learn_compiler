# Research: sources/rust/tests/ui/abi/non-rustic-unsized.rs

## Purpose
This ABI UI test focuses on `non rustic unsized`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- function `fn rust(_: [u8])`
- function `extern "C" fn c(_: [u8])`
- function `extern "system" fn system(_: [u8])`
- struct `struct CustomUnsized`
- function `extern "C" fn c_custom_unsized(x: CustomUnsized)`
- function `fn entry(x: [u8], y: [u8], z: [u8], w: CustomUnsized)`
- function `fn test_fn_ptr(rust: extern "Rust" fn(_: [u8]), c: extern "C" fn(_: [u8]), x: [u8], y: [u8])`
- function `fn test_extern(x: [u8], y: [u8])`
- foreign block `unsafe extern "Rust"`
- foreign block `unsafe extern "system"`
- function `extern "C" fn c_polymorphic<T: ?Sized>(_: T)`
- ABI strings exercised: `C`, `system`, `Rust`
- Feature gates used: `no_core`, `unsized_fn_params`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 4 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.
- The file contains 6 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- declares `extern crate minicore`
- imports `use minicore::*`
- depends on target ABI lowering for `C`, `system`, `Rust`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Expected diagnostics are part of the pass condition (4 annotation(s) found).
- The source has 66 line(s), keeping the regression surface compact and reviewable.
