# Research: sources/rust/tests/ui/abi/interrupt-returns-never-or-unit.rs

## Purpose
This ABI UI test focuses on `interrupt returns never or unit`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[x64] needs-llvm-components: x86" "[x64] compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=rlib" Compiletest directives include `revisions: x64 i686 riscv32 riscv64 avr msp430`, `build-pass`, `ignore-backends: gcc`.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- function `extern "avr-interrupt" fn avr_ret_never() -> !`
- function `extern "msp430-interrupt" fn msp430_ret_never() -> !`
- function `extern "riscv-interrupt-m" fn riscv_m_ret_never() -> !`
- function `extern "riscv-interrupt-s" fn riscv_s_ret_never() -> !`
- function `extern "x86-interrupt" fn x86_ret_never(_p: *const u8) -> !`
- function `extern "avr-interrupt" fn avr_ret_unit() -> ()`
- function `extern "msp430-interrupt" fn msp430_ret_unit() -> ()`
- function `extern "riscv-interrupt-m" fn riscv_m_ret_unit() -> ()`
- function `extern "riscv-interrupt-s" fn riscv_s_ret_unit() -> ()`
- function `extern "x86-interrupt" fn x86_ret_unit(_x: *const u8) -> ()`
- function `fn avr_ptr(_f: extern "avr-interrupt" fn() -> !)`
- ABI strings exercised: `avr-interrupt`, `msp430-interrupt`, `riscv-interrupt-m`, `riscv-interrupt-s`, `x86-interrupt`, `interrupt`
- import `use minicore::*`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.

## Dependencies
- compiletest directive `revisions: x64 i686 riscv32 riscv64 avr msp430`
- compiletest directive `ignore-backends: gcc`
- declares `extern crate minicore`
- imports `use minicore::*`
- depends on target ABI lowering for `avr-interrupt`, `msp430-interrupt`, `riscv-interrupt-m`, `riscv-interrupt-s`, `x86-interrupt`, `interrupt`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.

## Test/Build Signals
- Primary test signals: `revisions: x64 i686 riscv32 riscv64 avr msp430`; `build-pass`; `ignore-backends: gcc`
- Successful code generation/linking is the key signal; runtime assertions may be absent by design.
- The source has 111 line(s), keeping the regression surface compact and reviewable.
