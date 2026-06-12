# Research: sources/rust/tests/codegen-units/item-collection/trait-method-as-argument.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 15 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 15 expected diagnostic or known-failure markers.
- Source has 62 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 1 compiletest directive lines.
- Extracted 9 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `foo`: function declared as `fn foo(self) -> Self`.
- `foo`: function declared as `fn foo(self) -> u32`.
- `take_foo_once`: function declared as `fn take_foo_once<T, F: FnOnce(T) -> T>(f: F, arg: T) -> T`.
- `take_foo`: function declared as `fn take_foo<T, F: Fn(T) -> T>(f: F, arg: T) -> T`.
- `take_foo_mut`: function declared as `fn take_foo_mut<T, F: FnMut(T) -> T>(mut f: F, arg: T) -> T`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.
- `Trait`: trait/API contract declared as `trait Trait: Sized`.
- Implementation block `impl Trait for u32` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl Trait for char` supplies methods, trait behavior, or monomorphization roots.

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
- Mono-item checks: 15 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 15 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code -Zinline-mir=no.
- Representative mono items: //~ MONO_ITEM fn start; //~ MONO_ITEM fn take_foo_once::<u32, fn(u32) -> u32 {<u32 as Trait>::foo}>; //~ MONO_ITEM fn <u32 as Trait>::foo; //~ MONO_ITEM fn <fn(u32) -> u32 {<u32 as Trait>::foo} as std::ops::FnOnce<(u32,)>>::call_once - shim(fn(u32) -> u32 {<u32 as Trait>::foo}); //~ MONO_ITEM fn take_foo_once::<char, fn(char) -> char {<char as Trait>::foo}>.
