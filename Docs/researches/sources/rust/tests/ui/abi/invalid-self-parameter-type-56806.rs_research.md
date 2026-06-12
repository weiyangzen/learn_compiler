# Research: sources/rust/tests/ui/abi/invalid-self-parameter-type-56806.rs

## Purpose
This ABI UI test focuses on `invalid self parameter type 56806`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "https://github.com/rust-lang/rust/issues/56806" Expected diagnostic annotations are present, so the file is at least partly a negative UI test.

## Important APIs/Data Structures
- trait `pub trait Trait`
- function `fn dyn_instead_of_self(self: Box<dyn Trait>)`
- function `pub fn main()`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Negative flow is driven by 1 expected diagnostic annotation(s), so success means the compiler rejects or warns at the intended locations.

## Dependencies
- No external dependency is visible beyond the Rust compiler test harness and standard/core language items used directly in the file.

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.

## Risks
- Diagnostic wording/span drift is a risk because stderr annotations usually compare exact labels and locations.

## Test/Build Signals
- Expected diagnostics are part of the pass condition (1 annotation(s) found).
- The source has 7 line(s), keeping the regression surface compact and reviewable.
