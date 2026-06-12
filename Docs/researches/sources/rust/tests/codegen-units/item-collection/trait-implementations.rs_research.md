# Research: sources/rust/tests/codegen-units/item-collection/trait-implementations.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 11 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 11 expected diagnostic or known-failure markers.
- Source has 69 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 1 compiletest directive lines.
- Extracted 16 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `foo`: function declared as `fn foo(&self)`.
- `bar`: function declared as `fn bar<T>(&self, x: T)`.
- `bar`: function declared as `fn bar<T>(&self, _: T)`.
- `foo`: function declared as `fn foo(&self, x: T)`.
- `bar`: function declared as `fn bar<T2>(&self, x: T, y: T2)`.
- `foo`: function declared as `fn foo(&self, _: u32)`.
- `bar`: function declared as `fn bar<T2>(&self, _: u32, _: T2)`.
- `foo`: function declared as `fn foo(&self, _: T)`.
- `bar`: function declared as `fn bar<T2>(&self, _: T, _: T2)`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.
- `SomeTrait`: trait/API contract declared as `pub trait SomeTrait`.
- `SomeGenericTrait`: trait/API contract declared as `pub trait SomeGenericTrait<T>`.
- Additional declarations are present; the report samples the first 12 of 16 extracted declarations.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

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
- Mono-item checks: 11 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 11 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code -Zinline-mir=no.
- Representative mono items: //~ MONO_ITEM fn <i64 as SomeTrait>::foo; //~ MONO_ITEM fn <i32 as SomeTrait>::foo; //~ MONO_ITEM fn <f64 as SomeGenericTrait<u32>>::foo; //~ MONO_ITEM fn start; //~ MONO_ITEM fn <i32 as SomeTrait>::bar::<char>.
