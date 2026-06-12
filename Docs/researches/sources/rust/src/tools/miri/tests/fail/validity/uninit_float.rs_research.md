# Research: sources/rust/src/tools/miri/tests/fail/validity/uninit_float.rs

## Purpose
This failing test exercises Miri validity checking for scalar values, references, boxes, function pointers, trait objects, uninhabited values, and recursive validation. Source comments describe: This test is adapted from https://github.com/rust-lang/miri/issues/1340#issue-600900312.; Deliberately using `mem::uninitialized` to make sure that despite all the mitigations, we consider this UB.. The expected diagnostic centers on uninitialized. Key exercised mechanisms include unsafe.

## Important APIs/data structures
Declared items: `fn main()`. Important exercised APIs/constructs: `unsafe`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `std::mem::uninitialized`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `allow(deprecated, invalid_value)`. Semantic dependencies include `unsafe`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Validity failures can move when layout, niche, or scalar-valid-range rules evolve, especially for enums, dyn traits, and recursive containers. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: uninitialized`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
