# Research: sources/rust/tests/ui/abi/debug.rs

## Purpose
This ABI UI test focuses on `debug`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "This pattern is prepared for when we account for alignment in the niche." "Some attributes are only computed for release builds:" Compiletest directives include `normalize-stderr: "(abi|pref|unadjusted_abi_align): Align\([1-8] bytes\)" -> "$1: $$SOME_ALIGN"`, `normalize-stderr: "randomization_seed: \d+" -> "randomization_seed: $$SEED"`, `normalize-stderr: "(size): Size\([48] bytes\)" -> "$1: $$SOME_SIZE"`, `normalize-stderr: "(can_unwind): (true|false)" -> "$1: $$SOME_BOOL"`, `normalize-stderr: "(valid_range): 0\.\.=(4294967295|18446744073709551615)" -> "$1: $$FULL"`, `normalize-stderr: "(valid_range): [1-9]\.\.=(429496729[0-9]|1844674407370955161[0-9])" -> "$1: $$NON_NULL"`, `compile-flags: -O`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- struct `struct S`
- function `fn test(_x: u8) -> bool`
- type alias `type TestFnPtr`
- function `fn test_generic<T>(_x: *const T)`
- const item `const C: ()`
- impl block `impl S`
- function `fn assoc_test(&self)`
- type alias `type TestAbiEq`
- type alias `type TestAbiNe`
- type alias `type TestAbiNeLarger`
- type alias `type TestAbiNeFloat`
- Feature gates used: `rustc_attrs`, `no_core`
- import `use minicore::*`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 13 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `compile-flags: -O`
- compiletest directive `revisions: generic riscv64 loongarch64`
- compiletest directive `ignore-backends: gcc`
- declares `extern crate minicore`
- imports `use minicore::*`
- uses `#![no_std]`, so it depends on explicit core/lang-item, allocator, or panic-handler setup in the test crate

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `compile-flags: -O`; `revisions: generic riscv64 loongarch64`; `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (13 annotation(s) found).
- The source has 75 line(s), keeping the regression surface compact and reviewable.
