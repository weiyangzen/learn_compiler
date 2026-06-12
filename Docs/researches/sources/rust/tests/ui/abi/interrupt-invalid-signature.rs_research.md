# Research: sources/rust/tests/ui/abi/interrupt-invalid-signature.rs

## Purpose
This ABI UI test focuses on `interrupt invalid signature`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[x64] needs-llvm-components: x86" "[x64] compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=rlib" Compiletest directives include `revisions: x64 i686 riscv32 riscv64 avr msp430`, `ignore-backends: gcc`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- function `extern "msp430-interrupt" fn msp430_arg(_byte: u8)`
- function `extern "avr-interrupt" fn avr_arg(_byte: u8)`
- function `extern "riscv-interrupt-m" fn riscv_m_arg(_byte: u8)`
- function `extern "riscv-interrupt-s" fn riscv_s_arg(_byte: u8)`
- function `extern "avr-interrupt" fn avr_ret() -> u8`
- function `extern "msp430-interrupt" fn msp430_ret() -> u8`
- function `extern "riscv-interrupt-m" fn riscv_m_ret() -> u8`
- function `extern "riscv-interrupt-s" fn riscv_s_ret() -> u8`
- function `extern "x86-interrupt" fn x86_ret(_p: *const u8) -> u8`
- function `extern "x86-interrupt" fn x86_0()`
- function `extern "x86-interrupt" fn x86_1(_p1: *const u8)`
- ABI strings exercised: `interrupt`, `msp430-interrupt`, `avr-interrupt`, `riscv-interrupt-m`, `riscv-interrupt-s`, `x86-interrupt`
- import `use minicore::*`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 4 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `revisions: x64 i686 riscv32 riscv64 avr msp430`
- compiletest directive `ignore-backends: gcc`
- declares `extern crate minicore`
- imports `use minicore::*`
- depends on target ABI lowering for `interrupt`, `msp430-interrupt`, `avr-interrupt`, `riscv-interrupt-m`, `riscv-interrupt-s`, `x86-interrupt`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `revisions: x64 i686 riscv32 riscv64 avr msp430`; `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (4 annotation(s) found).
- The source has 127 line(s), keeping the regression surface compact and reviewable.
