# Research: sources/rust/src/tools/miri/tests/fail/stacked_borrows/deallocate_against_protector1.rs

## Purpose
This failing test exercises Stacked Borrows diagnostics for invalidated tags, protector violations, raw/shared/unique borrow interactions, and retagging behavior. Source comments describe: `f` may mutate, but it may not deallocate!. The file is a failing regression case named `deallocate-against-protector1`, so its observable signal is whether Miri accepts or rejects that scenario under the harness. Key exercised mechanisms include unsafe, and Box.

## Important APIs/data structures
Declared items: `fn inner(x: &mut i32, f: fn(&mut i32)`, and `fn main()`. Important exercised APIs/constructs: `unsafe`, and `Box`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `inner`, `f`, `Box::leak`, `Box::new`, `drop`, and `Box::from_raw`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`, and `Box`.

## Integration points
Miri compiletest fail harness and stderr pattern matching.

## Risks
Stacked Borrows tag-stack behavior is intentionally precise and model-specific; retag timing or protector rule changes can alter exact spans and messages. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
