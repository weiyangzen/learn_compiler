# Research: sources/rust/tests/incremental/thinlto/cgu_invalidated_when_export_removed.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on ThinLTO codegen-unit invalidation and reuse behavior. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: rust-lang/rust#69798: This is analogous to cgu_invalidated_when_export_added, but it covers the other direction. This is analogous to cgu_invalidated_when_import_added: we

## Important APIs/Data Structures
- Defined items: struct `Foo`; static `FOO`; `impl Drop for Foo`.
- Function surface: `drop`, `run`, `main`.
- Type and value anchors: `Foo`, `FOO`.

## Control Flow
- Entry and helper functions: `drop`, `run`, `main`.
- Notable call-like expressions or macro invocations include `with`.
- Revision gates drive alternate compiler states: `bpass1`, `bpass2`.
- Conditional compilation is part of the flow through `bpass1`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- revisions: revisions: bpass1 bpass2
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions: bpass1 bpass2; ignore-backends: gcc.
