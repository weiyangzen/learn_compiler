# Research: sources/rust/tests/incremental/static_refering_to_other_static3/issue.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on incremental compilation dependency invalidation and regression coverage. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended.

## Important APIs/Data Structures
- Defined items: static `A`; static `A`; static `B`; static `C`.
- Function surface: `main`.
- Type and value anchors: `A`, `B`, `C`.

## Control Flow
- Entry and helper functions: `main`.
- Notable call-like expressions or macro invocations include `assert_eq`.
- Revision gates drive alternate compiler states: `rpass1`, `rpass2`.
- Conditional compilation is part of the flow through `rpass1`, `rpass2`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- revisions: revisions:rpass1 rpass2
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions:rpass1 rpass2; ignore-backends: gcc.
