# Research: sources/rust/tests/codegen-units/item-collection/generic-functions.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 14 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 14 expected diagnostic or known-failure markers.
- Source has 55 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 1 compiletest directive lines.
- Extracted 5 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `foo1`: function declared as `fn foo1<T1>(a: T1) -> (T1, u32)`.
- `foo2`: function declared as `fn foo2<T1, T2>(a: T1, b: T2) -> (T1, T2)`.
- `foo3`: function declared as `fn foo3<T1, T2, T3>(a: T1, b: T2, c: T3) -> (T1, T2, T3)`.
- `lifetime_only`: public function declared as `pub fn lifetime_only<'a>(a: &'a u32) -> &'a u32`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.
- Conditional paths are present and are important for coverage, diagnostics, or codegen shape.

## Dependencies
- `//@ compile-flags:-Clink-dead-code -Zinline-mir=no`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags:-Clink-dead-code -Zinline-mir=no.
- Mono-item checks: 14 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 14 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code -Zinline-mir=no.
- Representative mono items: //~ MONO_ITEM fn lifetime_only; //~ MONO_ITEM fn start; //~ MONO_ITEM fn foo1::<i32>; //~ MONO_ITEM fn foo1::<i64>; //~ MONO_ITEM fn foo1::<&str>.
