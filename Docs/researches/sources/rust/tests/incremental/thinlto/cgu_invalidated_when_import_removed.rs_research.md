# Research: sources/rust/tests/incremental/thinlto/cgu_invalidated_when_import_removed.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on ThinLTO codegen-unit invalidation and reuse behavior. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: rust-lang/rust#59535: Consider a call-graph like `[A] -> [B -> D] <- [C]` (where the letters are functions and the modules are enclosed in `[]`)

## Important APIs/Data Structures
- Defined items: function `main`; function `foo`; function `bar`; function `baz`.
- Function surface: `main`, `foo`, `bar`, `baz`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `main`, `foo`, `bar`, `baz`.
- Notable call-like expressions or macro invocations include `symbol`, `build`, `inline`.
- Revision gates drive alternate compiler states: `bpass1`, `bpass2`.
- Conditional compilation is part of the flow through `bpass1`.

## Dependencies
- Local modules declared: `foo`, `bar`.

## Integration Points
- revisions: revisions: bpass1 bpass2
- compile-flags: compile-flags: -O -Zhuman-readable-cgu-names -Cllvm-args=-import-instr-limit=10
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions: bpass1 bpass2; compile-flags: -O -Zhuman-readable-cgu-names -Cllvm-args=-import-instr-limit=10; ignore-backends: gcc.
