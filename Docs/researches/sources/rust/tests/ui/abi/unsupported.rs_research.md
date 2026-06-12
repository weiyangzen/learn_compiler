# Research: sources/rust/tests/ui/abi/unsupported.rs

## Purpose
This ABI UI test focuses on `unsupported`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[x64] needs-llvm-components: x86" "[x64] compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=rlib" Compiletest directives include `revisions: x64 x64_win i686 aarch64 arm riscv32 riscv64`, `ignore-backends: gcc`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- function `extern "ptx-kernel" fn ptx()`
- function `fn ptx_ptr(f: extern "ptx-kernel" fn())`
- foreign block `extern "ptx-kernel" {}`
- function `extern "gpu-kernel" fn gpu()`
- function `extern "aapcs" fn aapcs()`
- function `fn aapcs_ptr(f: extern "aapcs" fn())`
- foreign block `extern "aapcs" {}`
- foreign block `extern "msp430-interrupt" {}`
- foreign block `extern "avr-interrupt" {}`
- foreign block `extern "riscv-interrupt-m" {}`
- foreign block `extern "x86-interrupt" {}`
- ABI strings exercised: `ptx-kernel`, `gpu-kernel`, `aapcs`, `msp430-interrupt`, `avr-interrupt`, `riscv-interrupt-m`, `x86-interrupt`, `thiscall`, `stdcall`, `stdcall-unwind`, `cdecl`, `cdecl-unwind`
- import `use minicore::*`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 15 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `revisions: x64 x64_win i686 aarch64 arm riscv32 riscv64`
- compiletest directive `ignore-backends: gcc`
- declares `extern crate minicore`
- imports `use minicore::*`
- depends on target ABI lowering for `ptx-kernel`, `gpu-kernel`, `aapcs`, `msp430-interrupt`, `avr-interrupt`, `riscv-interrupt-m`, `x86-interrupt`, `thiscall`, `stdcall`, `stdcall-unwind`, `cdecl`, `cdecl-unwind`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `revisions: x64 x64_win i686 aarch64 arm riscv32 riscv64`; `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (15 annotation(s) found).
- The source has 139 line(s), keeping the regression surface compact and reviewable.
