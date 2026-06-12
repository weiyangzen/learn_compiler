# Research: sources/rust/tests/ui/abi/swift-abi-non-apple.rs

## Purpose
This ABI UI test focuses on `swift abi non apple`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "The Swift ABI is only stable on Apple platforms, so it must be rejected" "on other targets even when the `abi_swift` feature gate is enabled." Compiletest directives include `needs-llvm-components: x86`, `compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=rlib`, `ignore-backends: gcc`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- foreign block `extern crate minicore;`
- function `extern "Swift" fn f()`
- trait `trait T`
- function `extern "Swift" fn m()`
- function `extern "Swift" fn dm()`
- struct `struct S`
- impl block `impl T for S`
- impl block `impl S`
- function `extern "Swift" fn im()`
- type alias `type TA`
- foreign block `extern "Swift" {}`
- ABI strings exercised: `Swift`
- Feature gates used: `no_core`, `lang_items`, `abi_swift`
- import `use minicore::*`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.
- Negative flow is driven by 7 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `needs-llvm-components: x86`
- compiletest directive `compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=rlib`
- compiletest directive `ignore-backends: gcc`
- declares `extern crate minicore`
- imports `use minicore::*`
- depends on target ABI lowering for `Swift`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `needs-llvm-components: x86`; `compile-flags: --target=x86_64-unknown-linux-gnu --crate-type=rlib`; `ignore-backends: gcc`
- Expected diagnostics are part of the pass condition (7 annotation(s) found).
- The source has 33 line(s), keeping the regression surface compact and reviewable.
