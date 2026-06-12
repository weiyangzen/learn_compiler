# Research: sources/rust/tests/codegen-units/item-collection/items-within-generic-items.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 6 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 6 expected diagnostic or known-failure markers.
- Source has 35 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 1 compiletest directive lines.
- Extracted 3 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `generic_fn`: function declared as `fn generic_fn<T>(a: T) -> (T, i32)`.
- `nested_fn`: function declared as `fn nested_fn(a: i32) -> i32`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.

## Dependencies
- `//@ compile-flags:-Clink-dead-code -Copt-level=0`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags:-Clink-dead-code -Copt-level=0.
- Mono-item checks: 6 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 6 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code -Copt-level=0.
- Representative mono items: //~ MONO_ITEM fn generic_fn::nested_fn; //~ MONO_ITEM fn start; //~ MONO_ITEM fn generic_fn::<i64>; //~ MONO_ITEM fn generic_fn::<u16>; //~ MONO_ITEM fn generic_fn::<i8>.
