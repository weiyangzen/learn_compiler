# Research: sources/rust/src/tools/miri/tests/fail/provenance/int_copy_looses_provenance3.rs

## Purpose
This failing test exercises Miri pointer provenance tracking where integer copies, transmutes, mixed pointers, and exposed addresses must not silently create valid access permissions. Source comments describe: Doing a copy at integer type should lose provenance.; This tests the case where provenacne is hiding in the discriminant of an enum.. The expected diagnostic centers on dangling. Key exercised mechanisms include unsafe, transmute, ptr, copy, read, and repr.

## Important APIs/data structures
Declared items: `fn main()`, and `type E`. Important exercised APIs/constructs: `unsafe`, `transmute`, `ptr`, `copy`, `read`, `repr`, and `store`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `repr`, `assert_eq`, `with_addr`, `mem::transmute`, `read`, and `addr`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::mem`. Crate/item attributes include `repr(C, usize)`, and `allow(unused)`. Semantic dependencies include `unsafe`, `transmute`, `ptr`, `copy`, `read`, `repr`, and `store`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Provenance diagnostics are model-sensitive; strict/exposed provenance policy changes can alter whether the same pointer manipulation fails early or late. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: dangling`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
