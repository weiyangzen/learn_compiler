# Research: sources/rust/tests/incremental/overlapping-impls-in-new-solver-issue-135514.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: Regression test for #135514 where the new solver didn't properly record deps for incremental compilation, similarly to `track-deps-in-new-solver.rs`. In this specially crafted example, @steffahn was able to trigger unsoundness with an overlapping

## Important APIs/Data Structures
- Defined items: trait `Trait`; trait `Other`; struct `S0`; struct `S`; struct `W`; type alias `Choose`; type alias `Choose`; type alias `Choose`; `impl Trait for S<T> where S0<T>: Trait`; `impl Other for T`; `impl Other for S<T>`; `impl Trait for W`; `impl Trait for S<W>`.
- Function surface: `main`.
- Type and value anchors: `Trait`, `Other`, `S0`, `S`, `W`, `Choose`.

## Control Flow
- Entry and helper functions: `main`.
- Revision gates drive alternate compiler states: `bpass1`, `bfail2`.
- Conditional compilation is part of the flow through `bpass1`, `bfail2`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- revisions: revisions: bpass1 bfail2
- compile-flags: compile-flags: -Znext-solver
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions: bpass1 bfail2; compile-flags: -Znext-solver.
