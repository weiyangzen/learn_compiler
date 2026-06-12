# Research: sources/rust/tests/ui/abi/unsized-args-in-c-abi-issues-94223-115845.rs

## Purpose
This ABI UI test focuses on `unsized args in c abi issues 94223 115845`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "Check that computing the fn abi for `bad`, with a external ABI fn ptr that is not FFI-safe, does" "While these get accepted, they should also not ICE." Compiletest directives include `check-pass`.

## Important APIs/Data Structures
- struct `struct Fat<T: ?Sized>`
- function `pub fn bad(f: extern "C" fn([u8]))`
- function `pub extern "C" fn declare_bad(_x: str)`
- function `pub extern "system" fn declare_more_bad(f: dyn FnOnce())`
- function `fn make_bad() -> extern "C" fn(Fat<[u8]>)`
- function `pub fn call_bad()`
- ABI strings exercised: `C`, `system`
- Feature gates used: `unsized_fn_params`
- attributes include `#![feature(unsized_fn_params)]`, `#[no_mangle]`

## Control Flow
- The file is primarily compile-time: parsing, type checking, linting, derive expansion, metadata generation, or codegen validation is the control path under test.

## Dependencies
- depends on target ABI lowering for `C`, `system`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.

## Test/Build Signals
- Primary test signals: `check-pass`
- Successful type checking/analysis is the key signal; the test need not produce an executable.
- The source has 31 line(s), keeping the regression surface compact and reviewable.
