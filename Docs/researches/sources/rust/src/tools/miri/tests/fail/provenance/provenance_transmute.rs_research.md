# Research: sources/rust/src/tools/miri/tests/fail/provenance/provenance_transmute.rs

## Purpose
This failing test exercises Miri pointer provenance tracking where integer copies, transmutes, mixed pointers, and exposed addresses must not silently create valid access permissions. Source comments describe: This is the example from; <https://github.com/rust-lang/unsafe-code-guidelines/issues/286#issuecomment-1085144431>.. The expected diagnostic centers on dangling pointer. Key exercised mechanisms include unsafe, transmute, and ptr.

## Important APIs/data structures
Declared items: `fn deref(left: *const u8, right: *const u8)`, and `fn main()`. Important exercised APIs/constructs: `unsafe`, `transmute`, and `ptr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `deref`, `mem::transmute`, `with_addr`, and `addr`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::mem`. Crate/item attributes include `allow(integer_to_ptr_transmutes)`. Semantic dependencies include `unsafe`, `transmute`, and `ptr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Provenance diagnostics are model-sensitive; strict/exposed provenance policy changes can alter whether the same pointer manipulation fails early or late. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: dangling pointer`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
