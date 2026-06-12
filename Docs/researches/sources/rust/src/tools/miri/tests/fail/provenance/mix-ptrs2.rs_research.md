# Research: sources/rust/src/tools/miri/tests/fail/provenance/mix-ptrs2.rs

## Purpose
This failing test exercises Miri pointer provenance tracking where integer copies, transmutes, mixed pointers, and exposed addresses must not silently create valid access permissions. Source comments describe: / Overwrite one byte of a pointer, then restore it.; Returns a value with the same provenance as `x` but 0 for the integer value.. The expected diagnostic centers on no provenance. Key exercised mechanisms include unsafe, transmute, ptr, write, and MaybeUninit.

## Important APIs/data structures
Declared items: `fn main()`, `fn zero_with_provenance(x: mem::MaybeUninit<u8>) -> mem::MaybeUninit<u8>`, and `static/const PTR_SIZE`. Important exercised APIs/constructs: `unsafe`, `transmute`, `ptr`, `write`, and `MaybeUninit`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `mem::transmute`, `zero_with_provenance`, `with_addr`, `ptr_bytes`, `len`, `assert_eq`, `as_ptr`, and `mem::MaybeUninit::new`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::mem`. Semantic dependencies include `unsafe`, `transmute`, `ptr`, `write`, and `MaybeUninit`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Provenance diagnostics are model-sensitive; strict/exposed provenance policy changes can alter whether the same pointer manipulation fails early or late. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: no provenance`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
