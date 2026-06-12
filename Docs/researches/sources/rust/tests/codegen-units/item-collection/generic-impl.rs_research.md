# Research: sources/rust/tests/codegen-units/item-collection/generic-impl.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 18 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 18 expected diagnostic or known-failure markers.
- Source has 68 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 1 compiletest directive lines.
- Extracted 12 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `id`: function declared as `fn id<T>(x: T) -> T`.
- `new`: function declared as `fn new(x: T) -> Struct<T>`.
- `get`: function declared as `fn get<T2>(self, x: T2) -> (T, T2)`.
- `foo`: public function declared as `pub fn foo(&self)`.
- `bar`: public function declared as `pub fn bar(&'a self)`.
- `baz`: public function declared as `pub fn baz<'b>(&'b self)`.
- `non_instantiated`: public function declared as `pub fn non_instantiated<T>(&self)`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.
- `Struct`: data type declared as `struct Struct<T>`.
- `LifeTimeOnly`: data type declared as `pub struct LifeTimeOnly<'a>`.
- Implementation block `impl<T> Struct<T>` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl<'a> LifeTimeOnly<'a>` supplies methods, trait behavior, or monomorphization roots.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.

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
- Mono-item checks: 18 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 18 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code -Zinline-mir=no.
- Representative mono items: //~ MONO_ITEM fn LifeTimeOnly::<'_>::foo; //~ MONO_ITEM fn LifeTimeOnly::<'_>::bar; //~ MONO_ITEM fn LifeTimeOnly::<'_>::baz; //~ MONO_ITEM fn start; //~ MONO_ITEM fn Struct::<i32>::new.
