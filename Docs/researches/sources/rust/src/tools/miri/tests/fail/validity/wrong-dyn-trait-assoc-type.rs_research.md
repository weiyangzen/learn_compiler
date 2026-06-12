# Research: sources/rust/src/tools/miri/tests/fail/validity/wrong-dyn-trait-assoc-type.rs

## Purpose
This failing test exercises Miri validity checking for scalar values, references, boxes, function pointers, trait objects, uninhabited values, and recursive validation. The expected diagnostic centers on wrong trait. Key exercised mechanisms include unsafe, transmute, and Box.

## Important APIs/data structures
Declared items: `fn foo(&self) -> Self::Assoc`, `fn foo(&self) -> T`, `fn main()`, `type alias Assoc`, `trait Trait`, and `extern fn foo(&self) -> Self::Assoc`. Important exercised APIs/constructs: `unsafe`, `transmute`, and `Box`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `foo`, `Box::new`, `std::mem::transmute`, and `println`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`, `transmute`, and `Box`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Validity failures can move when layout, niche, or scalar-valid-range rules evolve, especially for enums, dyn traits, and recursive containers. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: wrong trait`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
