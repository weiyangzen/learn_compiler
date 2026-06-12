# Research: sources/rust/tests/codegen-units/item-collection/auxiliary/cgu_extern_closures.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- Source has 22 lines and lives in `sources/rust/tests/codegen-units/item-collection/auxiliary`.
- Detected 1 compiletest directive lines.
- Extracted 3 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `inlined_fn`: public function declared as `pub fn inlined_fn(x: i32, y: i32) -> i32`.
- `inlined_fn_generic`: public function declared as `pub fn inlined_fn_generic<T>(x: i32, y: i32, z: T) -> (i32, T)`.
- `non_inlined_fn`: public function declared as `pub fn non_inlined_fn(x: i32, y: i32) -> i32`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.

## Dependencies
- `//@ compile-flags: -Zinline-mir=no`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags: -Zinline-mir=no.

## Local Notes
- Representative directives: //@ compile-flags: -Zinline-mir=no.
