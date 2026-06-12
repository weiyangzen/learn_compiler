# Research: sources/rust/tests/ui/abi/simd-abi-checks-s390x.rs

## Purpose
This ABI UI test focuses on `simd abi checks s390x`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[z10] compile-flags: --target s390x-unknown-linux-gnu -C target-cpu=z10" "[z10] needs-llvm-components: systemz" Compiletest directives include `revisions: z10 z13_no_vector z13_soft_float`, `ignore-backends: gcc`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- struct `pub struct i8x8`
- struct `pub struct i8x16`
- struct `pub struct i8x32`
- struct `pub struct Wrapper<T>`
- struct `pub struct TransparentWrapper<T>`
- impl block `impl Copy for i8x8 {}`
- impl block `impl Copy for i8x16 {}`
- impl block `impl Copy for i8x32 {}`
- impl block `impl<T: Copy> Copy for Wrapper<T> {}`
- impl block `impl<T: Copy> Copy for TransparentWrapper<T> {}`
- function `extern "C" fn vector_ret_small(x: &i8x8) -> i8x8`
- ABI strings exercised: `C`
- Feature gates used: `no_core`, `repr_simd`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 4 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.
- The file contains 12 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `revisions: z10 z13_no_vector z13_soft_float`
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
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `revisions: z10 z13_no_vector z13_soft_float`; `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (4 annotation(s) found).
- The source has 159 line(s), keeping the regression surface compact and reviewable.
