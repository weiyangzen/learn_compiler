# Research: sources/rust/tests/ui/abi/unsupported-in-impls.rs

## Purpose
This ABI UI test focuses on `unsupported in impls`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "Test for https://github.com/rust-lang/rust/issues/86232" "Due to AST-to-HIR lowering nuances, we used to allow unsupported ABIs to "leak" into the HIR" Compiletest directives include `compile-flags: --crate-type lib`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- struct `pub struct FnPtrBearer`
- impl block `impl FnPtrBearer`
- function `pub extern "rust-invalid" fn inherent_fn(self)`
- trait `pub trait Trait`
- function `extern "rust-invalid" fn trait_fn(self)`
- impl block `impl Trait for FnPtrBearer`
- ABI strings exercised: `rust-invalid`
- Feature gates used: `rustc_attrs`
- attributes include `#![feature(rustc_attrs)]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 1 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `compile-flags: --crate-type lib`
- depends on target ABI lowering for `rust-invalid`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `compile-flags: --crate-type lib`
- Expected diagnostics are part of the pass condition (1 annotation(s) found).
- The source has 36 line(s), keeping the regression surface compact and reviewable.
