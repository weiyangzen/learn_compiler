# Research: sources/rust/src/tools/miri/tests/fail/validity/invalid_char_match.rs

## Purpose
This failing test exercises Miri validity checking for scalar values, references, boxes, function pointers, trait objects, uninhabited values, and recursive validation. Source comments describe: Make sure we find these even with many checks disabled.. The expected diagnostic centers on interpreting an invalid 32-bit value as a char. Key exercised mechanisms include intrinsics, ptr, and align.

## Important APIs/data structures
Declared items: `fn switch_int(ptr: *const char)`, and `fn main()`. Important exercised APIs/constructs: `intrinsics`, `ptr`, and `align`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `custom_mir`, and `switch_int`. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::intrinsics::mir::*`. Crate/item attributes include `feature(core_intrinsics)`, `feature(custom_mir)`, and `custom_mir(dialect = "runtime", phase = "optimized")`. Semantic dependencies include `intrinsics`, `ptr`, and `align`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and Rust intrinsic lowering as interpreted by Miri.

## Risks
Validity failures can move when layout, niche, or scalar-valid-range rules evolve, especially for enums, dyn traits, and recursive containers. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: interpreting an invalid 32-bit value as a char`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
