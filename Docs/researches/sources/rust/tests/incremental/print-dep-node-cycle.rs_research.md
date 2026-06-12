# Research: sources/rust/tests/incremental/print-dep-node-cycle.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: Exercises a debug-assertions-only query cycle that when printing a valtree const in a dep node's debug representation, we end up invoking a query that also has a valtree const in its dep node's debug representation, which leads to a cycle (and ICE, since

## Important APIs/Data Structures
- Defined items: enum `Foo`; const `F`.
- Function surface: `hello`, `main`.
- Type and value anchors: `Foo`, `F`.

## Control Flow
- Entry and helper functions: `hello`, `main`.
- Notable call-like expressions or macro invocations include `cycle`, `feature`, `derive`, `inline`.
- Revision gates drive alternate compiler states: `rpass1`.

## Dependencies
- `use` imports: `std::marker::ConstParamTy`.
- Unstable features enabled: `adt_const_params`.

## Integration Points
- revisions: revisions: rpass1
- compile-flags: compile-flags: -Z query-dep-graph
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: compile-flags: -Z query-dep-graph; revisions: rpass1.
