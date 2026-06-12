# Research: sources/rust/tests/ui/abi/unsupported-varargs-fnptr.rs

## Purpose
This ABI UI test focuses on `unsupported varargs fnptr`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "FIXME(workingjubilee): add revisions and generalize to other platform-specific varargs ABIs," "preferably after the only-arch directive is enhanced with an "or pattern" syntax" Compiletest directives include `only-x86_64`, `compile-flags: -Clink-dead-code`. Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- function `fn aapcs(f: extern "aapcs" fn(usize, ...))`
- function `fn main()`
- ABI strings exercised: `rust-invalid`, `aapcs`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Negative flow is driven by 1 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- compiletest directive `only-x86_64`
- compiletest directive `compile-flags: -Clink-dead-code`
- depends on target ABI lowering for `rust-invalid`, `aapcs`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Primary test signals: `only-x86_64`; `compile-flags: -Clink-dead-code`
- Expected diagnostics are part of the pass condition (1 annotation(s) found).
- The source has 17 line(s), keeping the regression surface compact and reviewable.
