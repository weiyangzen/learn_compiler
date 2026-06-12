# Research: sources/rust/src/tools/miri/tests/fail/tree_borrows/subtree_traversal_skipping_diagnostics.rs

## Purpose
This failing test exercises Tree Borrows diagnostics for protected accesses, wildcard/exposed pointer behavior, frozen and conflicted states, and implicit write handling. Source comments describe: Shows the effect of the optimization of #4008.; The diagnostics change, but not the error itself.. The expected diagnostic centers on /write access through .* is forbidden/. Key exercised mechanisms include unsafe, ptr, read, and write.

## Important APIs/data structures
Declared items: `fn write_to_mut(m: &mut u8, other_ptr: *const u8)`, and `fn main()`. Important exercised APIs/constructs: `unsafe`, `ptr`, `read`, and `write`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `write_to_mut`, `std::hint::black_box`, and `core::ptr::addr_of`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`, `ptr`, `read`, and `write`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Tree Borrows is model-specific and stateful; small retag, exposure, or protector changes can change which access is reported first. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: /write access through .* is forbidden/`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
