# Research: sources/rust/tests/incremental/thinlto/independent_cgus_dont_affect_each_other.rs

## Purpose
This standalone test crate is an incremental-compilation regression test focused on ThinLTO codegen-unit invalidation and reuse behavior. It uses revision-specific source states and compiler flags to prove that dependency edges, stable hashes, diagnostics, or codegen reuse change only when intended. Source comments identify the local concern as: This test checks that a change in a CGU does not invalidate an unrelated CGU during incremental ThinLTO.

## Important APIs/Data Structures
- Defined items: function `inlined_fn`; function `caller`; function `unrelated_to_other_fns`.
- Function surface: `inlined_fn`, `caller`, `unrelated_to_other_fns`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `inlined_fn`, `caller`, `unrelated_to_other_fns`.
- Notable call-like expressions or macro invocations include `feature`, `rustc_expected_cgu_reuse`, `not`.
- Revision gates drive alternate compiler states: `bpass1`, `bpass2`, `bpass3`.
- Conditional compilation is part of the flow through `bpass1`.

## Dependencies
- `use` imports: `foo::inlined_fn`.
- Local modules declared: `foo`, `bar`, `baz`.
- Unstable features enabled: `rustc_attrs`.

## Integration Points
- revisions: revisions: bpass1 bpass2 bpass3
- compile-flags: compile-flags: -Z query-dep-graph -O
- ignore: ignore-backends: gcc
- Integrated with the incremental compiletest suite, where revisions, aux crates, and incremental cache reuse exercise dependency tracking across compiler sessions.

## Risks
- Revision-specific `cfg` blocks and auxiliary crates must stay aligned; changing one side can turn the test from a dependency-tracking check into a simple compile failure.
- Stable-hash or incremental-cache expectations can be invalidated by span, visibility, or item-order edits that look behaviorally neutral.

## Test/Build Signals
- Compiletest directives present: revisions: bpass1 bpass2 bpass3; compile-flags: -Z query-dep-graph -O; ignore-backends: gcc.
