# Research: sources/rust/tests/incremental/unrecoverable_query.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: If it is impossible to find query arguments just from the hash compiler should treat the node as red In this test prior to fixing compiler was having problems figuring out

## Important APIs/Data Structures
- Defined items: trait `P`; struct `S`; struct `T`; struct `Z`; enum `C`; type alias `A`; type alias `A`; `impl P for S`; `impl T<D>`.
- Function surface: `i`, `m`.
- Type and value anchors: `P`, `S`, `T`, `Z`, `C`, `A`.

## Control Flow
- Entry and helper functions: `i`, `m`.
- Notable call-like expressions or macro invocations include `allow`, `Up`, `Lorry`.
- Revision gates drive alternate compiler states: `bpass1`, `bpass2`.
- Conditional compilation is part of the flow through `bpass1`, `bpass2`.

## Dependencies
- Crate attributes include `allow(dead_code)`.

## Integration Points
- revisions: revisions: bpass1 bpass2
- compile-flags: compile-flags: --crate-type=lib
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions: bpass1 bpass2; compile-flags: --crate-type=lib; ignore-backends: gcc.
