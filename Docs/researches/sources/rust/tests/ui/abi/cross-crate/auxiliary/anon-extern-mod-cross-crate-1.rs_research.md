# Research: sources/rust/tests/ui/abi/cross-crate/auxiliary/anon-extern-mod-cross-crate-1.rs

## Purpose
This ABI UI test focuses on `anon extern mod cross crate 1`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary.

## Important APIs/Data Structures
- foreign block `extern "C"`
- function `pub fn rust_get_test_int() -> isize`
- ABI strings exercised: `C`
- attributes include `#[link(name = "rust_test_helpers", kind = "static")]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- For extern/cross-crate cases, control crosses a Rust/foreign or auxiliary-crate boundary and then returns to a compact assertion or compile-time check.

## Dependencies
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.

## Test/Build Signals
- Compiletest stderr matching or ordinary compile success/failure is the key signal, depending on inline annotations and default UI-test behavior.
- The source has 6 line(s), keeping the regression surface compact and reviewable.
