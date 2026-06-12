# Research: sources/rust/src/tools/miri/tests/fail/tree_borrows/implicit_writes/static_memory_modification.rs

## Purpose
This failing test exercises Tree Borrows diagnostics for protected accesses, wildcard/exposed pointer behavior, frozen and conflicted states, and implicit write handling. Source comments describe: Tests that inserting an implicit write to a read-only allocation generates the correct error message.. The expected diagnostic centers on mutable reference pointing to read-only memory. Key exercised mechanisms include unsafe, transmute, read, and write.

## Important APIs/data structures
Declared items: `fn main()`, `fn foo(_x: &mut usize)`, and `static/const X`. Important exercised APIs/constructs: `unsafe`, `transmute`, `read`, and `write`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `foo`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `allow(mutable_transmutes)`. Semantic dependencies include `unsafe`, `transmute`, `read`, and `write`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Tree Borrows is model-specific and stateful; small retag, exposure, or protector changes can change which access is reported first. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: mutable reference pointing to read-only memory`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
