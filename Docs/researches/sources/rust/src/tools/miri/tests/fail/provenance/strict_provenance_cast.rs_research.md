# Research: sources/rust/src/tools/miri/tests/fail/provenance/strict_provenance_cast.rs

## Purpose
This failing test exercises Miri pointer provenance tracking where integer copies, transmutes, mixed pointers, and exposed addresses must not silently create valid access permissions. The expected diagnostic centers on integer-to-pointer casts and `ptr::with_exposed_provenance` are not supported. Key exercised mechanisms include ptr.

## Important APIs/data structures
Declared items: `fn main()`. Important exercised APIs/constructs: `ptr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `ptr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Provenance diagnostics are model-sensitive; strict/exposed provenance policy changes can alter whether the same pointer manipulation fails early or late. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: integer-to-pointer casts and `ptr::with_exposed_provenance` are not supported`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
