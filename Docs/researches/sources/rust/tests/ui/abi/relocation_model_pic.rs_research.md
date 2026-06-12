# Research: sources/rust/tests/ui/abi/relocation_model_pic.rs

## Purpose
This ABI UI test focuses on `relocation_model_pic`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `run-pass`, `compile-flags: -C relocation-model=pic`, `needs-relocation-model-pic`.

## Important APIs/Data Structures
- function `fn main()`
- Feature gates used: `cfg_relocation_model`
- attributes include `#![feature(cfg_relocation_model)]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.

## Dependencies
- compiletest directive `compile-flags: -C relocation-model=pic`
- compiletest directive `needs-relocation-model-pic`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.

## Test/Build Signals
- Primary test signals: `run-pass`; `compile-flags: -C relocation-model=pic`; `needs-relocation-model-pic`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 8 line(s), keeping the regression surface compact and reviewable.
