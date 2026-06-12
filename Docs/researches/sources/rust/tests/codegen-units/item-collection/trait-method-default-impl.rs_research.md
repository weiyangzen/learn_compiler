# Research: sources/rust/tests/codegen-units/item-collection/trait-method-default-impl.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 9 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 9 expected diagnostic or known-failure markers.
- Source has 66 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 1 compiletest directive lines.
- Extracted 9 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `foo`: function declared as `fn foo(&self)`.
- `bar`: function declared as `fn bar<T>(&self, x: T) -> T`.
- `bar`: function declared as `fn bar<T2>(&self, x: T1, y: T2)`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.
- `SomeTrait`: trait/API contract declared as `trait SomeTrait`.
- `SomeGenericTrait`: trait/API contract declared as `trait SomeGenericTrait<T1>`.
- Implementation block `impl SomeTrait for i8` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl SomeGenericTrait<u64> for i32` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl<T1> SomeGenericTrait<T1> for u32` supplies methods, trait behavior, or monomorphization roots.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.
- Conditional paths are present and are important for coverage, diagnostics, or codegen shape.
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
- Mono-item checks: 9 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 9 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code -Zinline-mir=no.
- Representative mono items: //~ MONO_ITEM fn <i8 as SomeTrait>::foo; //~ MONO_ITEM fn <i32 as SomeGenericTrait<u64>>::foo; //~ MONO_ITEM fn start; //~ MONO_ITEM fn <i8 as SomeTrait>::bar::<char>; //~ MONO_ITEM fn <i8 as SomeTrait>::bar::<&str>.
