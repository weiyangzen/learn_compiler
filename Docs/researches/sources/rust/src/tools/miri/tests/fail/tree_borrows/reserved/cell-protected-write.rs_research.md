# Research: sources/rust/src/tools/miri/tests/fail/tree_borrows/reserved/cell-protected-write.rs

## Purpose
This failing test exercises Tree Borrows diagnostics for protected accesses, wildcard/exposed pointer behavior, frozen and conflicted states, and implicit write handling. Source comments describe: We disable the GC for this test because it would change what is printed.; Check how a Reserved with interior mutability. The expected diagnostic centers on /write access through .* is forbidden/. Key exercised mechanisms include unsafe, write, UnsafeCell, and Cell.

## Important APIs/data structures
Declared items: `fn main()`, and `fn write_second(x: &mut UnsafeCell<u8>, y: *mut u8)`. Important exercised APIs/constructs: `unsafe`, `write`, `UnsafeCell`, and `Cell`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `UnsafeCell::new`, `name`, `write_second`, `alloc_id`, `get`, and `print_state`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::cell::UnsafeCell`, and `mod utils`. Crate/item attributes include `path = "../../../utils/mod.rs"`, and `macro_use`. Semantic dependencies include `unsafe`, `write`, `UnsafeCell`, and `Cell`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and shared Miri test utilities imported by path.

## Risks
Tree Borrows is model-specific and stateful; small retag, exposure, or protector changes can change which access is reported first. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: /write access through .* is forbidden/`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
