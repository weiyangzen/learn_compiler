# Research: sources/rust/tests/codegen-units/partitioning/local-drop-glue.rs

## Purpose
- Codegen-unit partitioning test that checks how functions, statics, generics, drop glue, and inlined items are assigned to CGUs.
- It marks 7 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 7 expected diagnostic or known-failure markers.
- Source has 44 lines and lives in `sources/rust/tests/codegen-units/partitioning`.
- Detected 2 compiletest directive lines.
- Extracted 6 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `drop`: function declared as `fn drop(&mut self)`.
- `user`: public function declared as `pub fn user()`.
- `Struct`: data type declared as `pub struct Struct`.
- `Outer`: data type declared as `pub struct Outer`.
- `Struct2`: data type declared as `struct Struct2`.
- Implementation block `impl Drop for Struct` supplies methods, trait behavior, or monomorphization roots.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags: -Copt-level=0`
- `use super::Struct`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags: -Copt-level=0.
- Mono-item checks: 7 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 7 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ incremental; //@ compile-flags: -Copt-level=0.
- Representative mono items: //~ MONO_ITEM fn std::ptr::drop_glue::<Struct> - shim(Some(Struct)) @@ local_drop_glue-fallback.cgu[External]; //~ MONO_ITEM fn <Struct as std::ops::Drop>::drop @@ local_drop_glue-fallback.cgu[External]; //~ MONO_ITEM fn std::ptr::drop_glue::<Outer> - shim(Some(Outer)) @@ local_drop_glue-fallback.cgu[External]; //~ MONO_ITEM fn user @@ local_drop_glue[External]; //~ MONO_ITEM fn std::ptr::drop_glue::<mod1::Struct2> - shim(Some(mod1::Struct2)) @@ local_drop_glue-fallback.cgu[External].
