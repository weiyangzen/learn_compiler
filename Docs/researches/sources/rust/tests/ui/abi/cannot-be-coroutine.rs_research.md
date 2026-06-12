# Research: sources/rust/tests/ui/abi/cannot-be-coroutine.rs

## Purpose
This ABI UI test focuses on `cannot be coroutine`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[x64] needs-llvm-components: x86" "[x64] compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=rlib" Compiletest directives include `edition: 2021`, `revisions: x64 x64_win i686 riscv32 riscv64 avr msp430 amdgpu nvptx`, `ignore-backends: gcc`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- ABI strings exercised: `avr-interrupt`, `msp430-interrupt`, `riscv-interrupt-m`, `riscv-interrupt-s`, `x86-interrupt`, `gpu-kernel`
- import `use minicore::*`
- crate dependency `extern crate minicore`
- attributes include `#![feature(`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 7 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `edition: 2021`
- compiletest directive `revisions: x64 x64_win i686 riscv32 riscv64 avr msp430 amdgpu nvptx`
- compiletest directive `ignore-backends: gcc`
- declares `extern crate minicore`
- imports `use minicore::*`
- depends on target ABI lowering for `avr-interrupt`, `msp430-interrupt`, `riscv-interrupt-m`, `riscv-interrupt-s`, `x86-interrupt`, `gpu-kernel`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `revisions: x64 x64_win i686 riscv32 riscv64 avr msp430 amdgpu nvptx`; `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (7 annotation(s) found).
- The source has 64 line(s), keeping the regression surface compact and reviewable.
