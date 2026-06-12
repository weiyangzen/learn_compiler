# Research: sources/rust/src/tools/miri/tests/fail/tree_borrows/implicit_writes/as_mut_ptr.rs

## Purpose
This failing test exercises Tree Borrows diagnostics for protected accesses, wildcard/exposed pointer behavior, frozen and conflicted states, and implicit write handling. Source comments describe: This code no longer works using implicit writes in tree borrows.; This code tests that. The passing version is in `pass/tree_borrows/implicit_writes/as_mut_ptr.rs`.. The expected diagnostic centers on /Undefined Behavior: reborrow through .* at .* is forbidden/. Key exercised mechanisms include unsafe, ptr, and write.

## Important APIs/data structures
Declared items: `fn main()`. Important exercised APIs/constructs: `unsafe`, `ptr`, and `write`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `std::ptr::from_mut`, `as_mut_ptr`, and `println`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`, `ptr`, and `write`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Tree Borrows is model-specific and stateful; small retag, exposure, or protector changes can change which access is reported first. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: /Undefined Behavior: reborrow through .* at .* is forbidden/`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
