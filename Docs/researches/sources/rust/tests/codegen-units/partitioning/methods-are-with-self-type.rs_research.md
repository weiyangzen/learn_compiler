# Research: sources/rust/tests/codegen-units/partitioning/methods-are-with-self-type.rs

## Purpose
- Codegen-unit partitioning test that checks how functions, statics, generics, drop glue, and inlined items are assigned to CGUs.
- It marks 9 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 9 expected diagnostic or known-failure markers.
- Source has 67 lines and lives in `sources/rust/tests/codegen-units/partitioning`.
- Detected 2 compiletest directive lines.
- Extracted 13 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `method`: public function declared as `pub fn method(&self)`.
- `associated_fn`: public function declared as `pub fn associated_fn()`.
- `associated_fn`: public function declared as `pub fn associated_fn(_: T1, _: T2)`.
- `foo`: function declared as `fn foo(&self)`.
- `default`: function declared as `fn default(&self)`.
- `start`: public function declared as `pub fn start()`.
- `SomeType`: data type declared as `pub struct SomeType`.
- `SomeGenericType`: data type declared as `struct SomeGenericType<T1, T2>(T1, T2)`.
- `Trait`: trait/API contract declared as `trait Trait`.
- `Struct`: data type declared as `pub struct Struct`.
- Implementation block `impl SomeType` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl<T1, T2> SomeGenericType<T1, T2>` supplies methods, trait behavior, or monomorphization roots.
- Additional declarations are present; the report samples the first 12 of 13 extracted declarations.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags: -Copt-level=0`
- `use super::{SomeGenericType, SomeType}`
- `mod type1 {`
- `mod type2 {`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags: -Copt-level=0.
- Mono-item checks: 9 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 9 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ incremental; //@ compile-flags: -Copt-level=0.
- Representative mono items: //~ MONO_ITEM fn mod1::<impl SomeType>::method @@ methods_are_with_self_type[External]; //~ MONO_ITEM fn mod1::<impl SomeType>::associated_fn @@ methods_are_with_self_type[External]; //~ MONO_ITEM fn start @@ methods_are_with_self_type[External]; //~ MONO_ITEM fn mod1::<impl SomeGenericType<u32, u64>>::method @@ methods_are_with_self_type.volatile[External]; //~ MONO_ITEM fn mod1::<impl SomeGenericType<char, &str>>::associated_fn @@ methods_are_with_self_type.volatile[External].
