# Research: sources/rust/src/tools/miri/tests/fail/tree_borrows/wildcard/strongly_protected_wildcard.rs

## Purpose
This failing test exercises Tree Borrows diagnostics for protected accesses, wildcard/exposed pointer behavior, frozen and conflicted states, and implicit write handling. Source comments describe: `f` may mutate, but it may not deallocate!; `f` takes a raw pointer so that the only protector. The file is a failing regression case named `strongly-protected-wildcard`, so its observable signal is whether Miri accepts or rejects that scenario under the harness. Key exercised mechanisms include unsafe, and Box.

## Important APIs/data structures
Declared items: `fn inner(x: &mut i32, f: fn(usize)`, and `fn main()`. Important exercised APIs/constructs: `unsafe`, and `Box`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `inner`, `f`, `Box::leak`, `Box::new`, `drop`, and `Box::from_raw`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`, and `Box`.

## Integration points
Miri compiletest fail harness and stderr pattern matching.

## Risks
Tree Borrows is model-specific and stateful; small retag, exposure, or protector changes can change which access is reported first. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
