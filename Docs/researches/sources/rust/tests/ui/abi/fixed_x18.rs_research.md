# Research: sources/rust/tests/ui/abi/fixed_x18.rs

## Purpose
This ABI UI test focuses on `fixed_x18`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "This tests that -Zfixed-x18 causes a compilation failure on targets other than aarch64." "Behavior on aarch64 is tested by tests/codegen-llvm/fixed-x18.rs." Compiletest directives include `revisions: x64 i686 arm riscv32 riscv64`, `dont-check-compiler-stderr`, `compile-flags: -Zfixed-x18`, `ignore-backends: gcc`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- trait `trait PointeeSized`
- trait `trait MetaSized: PointeeSized`
- trait `trait Sized: MetaSized`
- Feature gates used: `no_core`, `lang_items`
- attributes include `#![feature(no_core, lang_items)]`, `#[lang = "pointee_sized"]`, `#[lang = "meta_sized"]`, `#[lang = "sized"]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 1 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `revisions: x64 i686 arm riscv32 riscv64`
- compiletest directive `compile-flags: -Zfixed-x18`
- compiletest directive `ignore-backends: gcc`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `revisions: x64 i686 arm riscv32 riscv64`; `compile-flags: -Zfixed-x18`; `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (1 annotation(s) found).
- The source has 31 line(s), keeping the regression surface compact and reviewable.
