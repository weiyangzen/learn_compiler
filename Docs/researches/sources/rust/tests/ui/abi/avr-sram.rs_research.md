# Research: sources/rust/tests/ui/abi/avr-sram.rs

## Purpose
This ABI UI test focuses on `avr sram`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[has_sram] compile-flags: --target avr-none -C target-cpu=atmega328p" "[has_sram] needs-llvm-components: avr" Compiletest directives include `revisions: has_sram no_sram disable_sram`, `build-pass`, `ignore-backends: gcc`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- Feature gates used: `no_core`
- attributes include `#![feature(no_core)]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 2 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `revisions: has_sram no_sram disable_sram`
- compiletest directive `ignore-backends: gcc`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `revisions: has_sram no_sram disable_sram`; `build-pass`; `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (2 annotation(s) found).
- The source has 15 line(s), keeping the regression surface compact and reviewable.
