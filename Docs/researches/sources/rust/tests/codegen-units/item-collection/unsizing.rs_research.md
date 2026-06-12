# Research: sources/rust/tests/codegen-units/item-collection/unsizing.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 8 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 8 expected diagnostic or known-failure markers.
- Source has 89 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 1 compiletest directive lines.
- Extracted 13 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `foo`: function declared as `fn foo(&self)`.
- `drop`: function declared as `fn drop(&mut self)`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.
- `Trait`: trait/API contract declared as `trait Trait`.
- `Struct`: data type declared as `struct Struct<T: ?Sized>`.
- `Wrapper`: data type declared as `struct Wrapper<T: ?Sized>(#[allow(dead_code)] *const T)`.
- `PresentDrop`: data type declared as `struct PresentDrop`.
- Implementation block `impl Trait for bool` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl Trait for char` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl Trait for f64` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl Trait for u32` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl Drop for PresentDrop` supplies methods, trait behavior, or monomorphization roots.
- Additional declarations are present; the report samples the first 12 of 13 extracted declarations.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags:-Zmir-opt-level=0 -O`
- `use std::marker::Unsize`
- `use std::ops::CoerceUnsized`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags:-Zmir-opt-level=0 -O.
- Mono-item checks: 8 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 8 expected error/warning markers are embedded in comments.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ compile-flags:-Zmir-opt-level=0 -O.
- Representative mono items: //~ MONO_ITEM fn start; //~ MONO_ITEM fn <bool as Trait>::foo; //~ MONO_ITEM fn <char as Trait>::foo; //~ MONO_ITEM fn <f64 as Trait>::foo; //~ MONO_ITEM fn <u32 as Trait>::foo.
