# Research: sources/rust/tests/ui/abi/simd-abi-checks-avx.rs

## Purpose
This ABI UI test focuses on `simd abi checks avx`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `only-x86_64`, `compile-flags: -C target-feature=-avx`, `ignore-parallel-frontend post-monomorphization errors`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- struct `struct Wrapper`
- function `unsafe extern "C" fn w(_: Wrapper)`
- function `unsafe extern "C" fn f(_: __m256)`
- function `unsafe extern "C" fn g() -> __m256`
- function `unsafe extern "C" fn favx() -> __m256`
- function `unsafe extern "C" fn gavx(_: __m256)`
- function `fn as_f64x8(d: __m512d) -> std::simd::f64x8`
- function `unsafe fn test()`
- function `unsafe fn in_closure() -> impl FnOnce() -> __m256`
- function `fn main()`
- foreign block `extern "C"`
- function `fn some_extern() -> __m256`
- ABI strings exercised: `C`
- Feature gates used: `portable_simd`, `simd_ffi`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `unsafe { std::mem::transmute(d) }`; `let arg = std::mem::transmute([0.0f64; 8]);`
- Negative flow is driven by 3 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.
- The file contains 14 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `only-x86_64`
- compiletest directive `compile-flags: -C target-feature=-avx`
- compiletest directive `ignore-parallel-frontend post-monomorphization errors`
- imports `use std::arch::x86_64::*`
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
- Primary test signals: `only-x86_64`; `compile-flags: -C target-feature=-avx`; `ignore-parallel-frontend post-monomorphization errors`
- Expected diagnostics are part of the pass condition (3 annotation(s) found).
- The source has 98 line(s), keeping the regression surface compact and reviewable.
