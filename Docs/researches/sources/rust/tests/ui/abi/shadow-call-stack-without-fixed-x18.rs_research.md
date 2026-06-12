# Research: sources/rust/tests/ui/abi/shadow-call-stack-without-fixed-x18.rs

## Purpose
This ABI UI test focuses on `shadow call stack without fixed x18`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "dont-check-compiler-stderr" Compiletest directives include `compile-flags: --target aarch64-unknown-none -Zsanitizer=shadow-call-stack`, `dont-check-compiler-stderr`, `needs-llvm-components: aarch64`, `ignore-backends: gcc`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- trait `trait PointeeSized`
- trait `trait MetaSized: PointeeSized`
- trait `trait Sized: MetaSized`
- function `pub fn foo()`
- Feature gates used: `no_core`, `lang_items`
- attributes include `#![allow(internal_features)]`, `#![feature(no_core, lang_items)]`, `#[lang = "pointee_sized"]`, `#[lang = "meta_sized"]`, `#[lang = "sized"]`, `#[no_mangle]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 1 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `compile-flags: --target aarch64-unknown-none -Zsanitizer=shadow-call-stack`
- compiletest directive `needs-llvm-components: aarch64`
- compiletest directive `ignore-backends: gcc`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `compile-flags: --target aarch64-unknown-none -Zsanitizer=shadow-call-stack`; `needs-llvm-components: aarch64`; `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (1 annotation(s) found).
- The source has 23 line(s), keeping the regression surface compact and reviewable.
