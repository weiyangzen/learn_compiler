# Research: sources/rust/tests/incremental/slice-pattern-const-ice-83085.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: issue: rust-lang/rust#83085 incremental ICE: forcing query with already existing `DepNode` this used to fail to build straight away without needing any kind of stage1/2 builds but tidy demands it

## Important APIs/Data Structures
- Defined items: struct `Id`; const `BOO`; const `FLAG`; const `FLAG`.
- Function surface: `main`, `visit_struct`, `visit_struct2`.
- Type and value anchors: `Id`, `BOO`, `FLAG`.

## Control Flow
- Entry and helper functions: `main`, `visit_struct`, `visit_struct2`.
- Notable call-like expressions or macro invocations include `derive`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- revisions: revisions:rpass1 rpass2
- compile-flags: compile-flags: -Zincremental-verify-ich=yes
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: compile-flags: -Zincremental-verify-ich=yes; revisions:rpass1 rpass2; ignore-backends: gcc.
