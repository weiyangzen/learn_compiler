# Research: sources/rust/tests/ui/abi/sparcv8plus.rs

## Purpose
This ABI UI test focuses on `sparcv8plus`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "[sparc] compile-flags: --target sparc-unknown-none-elf" "[sparc] needs-llvm-components: sparc" Compiletest directives include `revisions: sparc sparcv8plus sparc_cpu_v9 sparc_feature_v8plus sparc_cpu_v9_feature_v8plus`, `ignore-backends: gcc`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- Feature gates used: `no_core`, `rustc_attrs`, `lang_items`
- import `use minicore::*`
- crate dependency `extern crate minicore`
- attributes include `#![feature(no_core, rustc_attrs, lang_items)]`, `#[cfg(all(not(target_feature = "v8plus"), not(target_feature = "v9")))]`, `#[cfg(all(target_feature = "v8plus", target_feature = "v9"))]`, `#[cfg(all(target_feature = "v8plus", not(target_feature = "v9")))]`, `#[cfg(all(not(target_feature = "v8plus"), target_feature = "v9"))]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 5 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `revisions: sparc sparcv8plus sparc_cpu_v9 sparc_feature_v8plus sparc_cpu_v9_feature_v8plus`
- compiletest directive `ignore-backends: gcc`
- declares `extern crate minicore`
- imports `use minicore::*`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `revisions: sparc sparcv8plus sparc_cpu_v9 sparc_feature_v8plus sparc_cpu_v9_feature_v8plus`; `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (5 annotation(s) found).
- The source has 45 line(s), keeping the regression surface compact and reviewable.
