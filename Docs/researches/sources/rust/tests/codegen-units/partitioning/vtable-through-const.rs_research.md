# Research: sources/rust/tests/codegen-units/partitioning/vtable-through-const.rs

## Purpose
- Codegen-unit partitioning test that checks how functions, statics, generics, drop glue, and inlined items are assigned to CGUs.
- It marks 8 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 8 expected diagnostic or known-failure markers.
- Source has 97 lines and lives in `sources/rust/tests/codegen-units/partitioning`.
- Detected 2 compiletest directive lines.
- Extracted 23 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `drop`: function declared as `fn drop(&mut self)`.
- `do_something`: function declared as `fn do_something(&self)`.
- `do_something_else`: function declared as `fn do_something_else(&self)`.
- `do_something`: function declared as `fn do_something(&self, x: T) -> T`.
- `do_something_else`: function declared as `fn do_something_else(&self, x: T) -> T`.
- `id`: function declared as `fn id<T>(x: T) -> T`.
- `main`: public function declared as `pub fn main()`.
- `NeedsDrop`: data type declared as `struct NeedsDrop`.
- `Trait1`: trait/API contract declared as `pub trait Trait1`.
- `Trait1Gen`: trait/API contract declared as `pub trait Trait1Gen<T>`.
- `Trait2`: trait/API contract declared as `pub trait Trait2`.
- `Trait2Gen`: trait/API contract declared as `pub trait Trait2Gen<T>`.
- Additional declarations are present; the report samples the first 12 of 23 extracted declarations.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags: -Copt-level=0`
- `mod mod1 {`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags: -Copt-level=0.
- Mono-item checks: 8 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 8 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ incremental; //@ compile-flags: -Copt-level=0.
- Representative mono items: //~ MONO_ITEM fn main @@ vtable_through_const[External]; //~ MONO_ITEM fn <mod1::NeedsDrop as std::ops::Drop>::drop @@ vtable_through_const-fallback.cgu[External]; //~ MONO_ITEM fn std::ptr::drop_glue::<mod1::NeedsDrop> - shim(Some(mod1::NeedsDrop)) @@ vtable_through_const-fallback.cgu[External]; //~ MONO_ITEM fn <mod1::NeedsDrop as mod1::Trait1>::do_something_else @@ vtable_through_const-mod1.volatile[External]; //~ MONO_ITEM fn <mod1::NeedsDrop as mod1::Trait1>::do_something @@ vtable_through_const-mod1.volatile[External].
