# Research: sources/rust/src/tools/miri/tests/fail/validity/dangling_ref3.rs

## Purpose
This failing test exercises Miri validity checking for scalar values, references, boxes, function pointers, trait objects, uninhabited values, and recursive validation. Source comments describe: Make sure we catch this even without Stacked Borrows. The expected diagnostic centers on dangling reference (use-after-free). Key exercised mechanisms include unsafe, and transmute.

## Important APIs/data structures
Declared items: `fn dangling() -> *const u8`, and `fn main()`. Important exercised APIs/constructs: `unsafe`, and `transmute`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `dangling`, `mem::transmute`, and `reference`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::mem`. Crate/item attributes include `allow(dangling_pointers_from_locals)`. Semantic dependencies include `unsafe`, and `transmute`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Validity failures can move when layout, niche, or scalar-valid-range rules evolve, especially for enums, dyn traits, and recursive containers. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: dangling reference (use-after-free)`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
