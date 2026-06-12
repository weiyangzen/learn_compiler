# Research: sources/rust/src/tools/miri/tests/fail/stacked_borrows/invalidate_against_protector1.rs

## Purpose
This failing test exercises Stacked Borrows diagnostics for invalidated tags, protector violations, raw/shared/unique borrow interactions, and retagging behavior. Source comments describe: If `x` and `y` alias, retagging is fine with this... but we really; shouldn't be allowed to use `x` at all because `y` was assumed to be. The expected diagnostic centers on protect. Key exercised mechanisms include unsafe.

## Important APIs/data structures
Declared items: `fn inner(x: *mut i32, _y: &mut i32)`, and `fn main()`. Important exercised APIs/constructs: `unsafe`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `inner`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Stacked Borrows tag-stack behavior is intentionally precise and model-specific; retag timing or protector rule changes can alter exact spans and messages. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: protect`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
