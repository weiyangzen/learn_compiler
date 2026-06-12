# Research: sources/rust/tests/codegen-units/item-collection/instantiation-through-vtable.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 5 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 5 expected diagnostic or known-failure markers.
- Source has 39 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 1 compiletest directive lines.
- Extracted 6 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `foo`: function declared as `fn foo(&self) -> u32`.
- `bar`: function declared as `fn bar(&self)`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.
- `Trait`: trait/API contract declared as `trait Trait`.
- `Struct`: data type declared as `struct Struct<T>`.
- Implementation block `impl<T> Trait for Struct<T>` supplies methods, trait behavior, or monomorphization roots.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags:-Clink-dead-code -Zmir-opt-level=0`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags:-Clink-dead-code -Zmir-opt-level=0.
- Mono-item checks: 5 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 5 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code -Zmir-opt-level=0.
- Representative mono items: //~ MONO_ITEM fn start; //~ MONO_ITEM fn <Struct<u32> as Trait>::foo; //~ MONO_ITEM fn <Struct<u32> as Trait>::bar; //~ MONO_ITEM fn <Struct<u64> as Trait>::foo; //~ MONO_ITEM fn <Struct<u64> as Trait>::bar.
