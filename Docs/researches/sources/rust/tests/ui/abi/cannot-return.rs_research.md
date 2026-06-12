# Research: sources/rust/tests/ui/abi/cannot-return.rs

## Purpose
This ABI UI test focuses on `cannot return`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[amdgpu] needs-llvm-components: amdgpu" "[amdgpu] compile-flags: --target amdgcn-amd-amdhsa -Ctarget-cpu=gfx900 --crate-type=rlib" Compiletest directives include `ignore-backends: gcc`, `edition: 2024`, `revisions: amdgpu nvptx`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- function `extern "gpu-kernel" fn ret_i32() -> i32`
- ABI strings exercised: `gpu-kernel`
- Feature gates used: `no_core`, `abi_gpu_kernel`
- import `use minicore::*`
- crate dependency `extern crate minicore`
- attributes include `#![feature(no_core, abi_gpu_kernel)]`, `#[unsafe(no_mangle)]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 1 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `ignore-backends: gcc`
- compiletest directive `edition: 2024`
- compiletest directive `revisions: amdgpu nvptx`
- declares `extern crate minicore`
- imports `use minicore::*`
- depends on target ABI lowering for `gpu-kernel`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `ignore-backends: gcc`; `revisions: amdgpu nvptx`
- Expected diagnostics are part of the pass condition (1 annotation(s) found).
- The source has 18 line(s), keeping the regression surface compact and reviewable.
