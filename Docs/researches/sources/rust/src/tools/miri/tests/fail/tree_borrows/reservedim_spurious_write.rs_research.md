# Research: sources/rust/src/tools/miri/tests/fail/tree_borrows/reservedim_spurious_write.rs

## Purpose
This failing test exercises Tree Borrows diagnostics for protected accesses, wildcard/exposed pointer behavior, frozen and conflicted states, and implicit write handling. Source comments describe: Illustrating a problematic interaction between Reserved, interior mutability,; and protectors, that makes spurious writes fail in the previous model of Tree Borrows.. The expected diagnostic centers on /write access through .* is forbidden/. Key exercised mechanisms include unsafe, thread, ptr, read, write, and Cell.

## Important APIs/data structures
Declared items: `fn main()`, `fn inner(x: &mut u8, b: IdxBarrier)`, `fn inner(y: &mut Cell<()`, `type SendPtr`, and `type alias IdxBarrier`. Important exercised APIs/constructs: `unsafe`, `thread`, `ptr`, `read`, `write`, `Cell`, and `align`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `read`, `initialize`, `exit`, `derive`, `synchronized`, `let`, `eprintln`, and `wait`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::cell::Cell`, `use std::sync::{Arc, Barrier}`, and `use std::thread`. Crate/item attributes include `derive(Copy, Clone)`. Semantic dependencies include `unsafe`, `thread`, `ptr`, `read`, `write`, `Cell`, and `align`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Tree Borrows is model-specific and stateful; small retag, exposure, or protector changes can change which access is reported first. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: /write access through .* is forbidden/`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
