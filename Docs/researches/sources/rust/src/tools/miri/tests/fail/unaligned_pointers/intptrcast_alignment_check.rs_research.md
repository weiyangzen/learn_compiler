# Research: sources/rust/src/tools/miri/tests/fail/unaligned_pointers/intptrcast_alignment_check.rs

## Purpose
This failing test exercises Miri alignment checks for references, raw pointers, atomics, packed fields, dynamic alignment, and promised alignment metadata. Source comments describe: With the symbolic alignment check, even with intptrcast and without; validation, we want to be *sure* to catch bugs that arise from pointers being. The expected diagnostic centers on with alignment 1, but alignment 2 is required. Key exercised mechanisms include unsafe, ptr, and align.

## Important APIs/data structures
Declared items: `fn main()`. Important exercised APIs/constructs: `unsafe`, `ptr`, and `align`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `println`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`, `ptr`, and `align`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Alignment checks depend on layout, target pointer width, and whether an operation creates a reference or only a raw pointer. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: with alignment 1, but alignment 2 is required`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
