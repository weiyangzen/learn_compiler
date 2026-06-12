# Research: sources/rust/tests/codegen-units/partitioning/extern-drop-glue.rs

## Purpose
- Codegen-unit partitioning test that checks how functions, statics, generics, drop glue, and inlined items are assigned to CGUs.
- It marks 5 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 5 expected diagnostic or known-failure markers.
- Source has 32 lines and lives in `sources/rust/tests/codegen-units/partitioning`.
- Detected 3 compiletest directive lines.
- Extracted 2 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `user`: public function declared as `pub fn user()`.
- `LocalStruct`: data type declared as `struct LocalStruct(cgu_extern_drop_glue::Struct)`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags: -Copt-level=0`
- `//@ aux-build:cgu_extern_drop_glue.rs`
- `extern crate cgu_extern_drop_glue`
- `use cgu_extern_drop_glue`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Cross-crate behavior is explicit through `extern crate`, usually paired with an auxiliary source in the provided list.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags: -Copt-level=0; //@ aux-build:cgu_extern_drop_glue.rs.
- Mono-item checks: 5 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 5 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ incremental; //@ compile-flags: -Copt-level=0; //@ aux-build:cgu_extern_drop_glue.rs.
- Representative mono items: //~ MONO_ITEM fn std::ptr::drop_glue::<cgu_extern_drop_glue::Struct> - shim(Some(cgu_extern_drop_glue::Struct)) @@ extern_drop_glue-fallback.cgu[External]; //~ MONO_ITEM fn user @@ extern_drop_glue[External]; //~ MONO_ITEM fn std::ptr::drop_glue::<LocalStruct> - shim(Some(LocalStruct)) @@ extern_drop_glue-fallback.cgu[External]; //~ MONO_ITEM fn mod1::user @@ extern_drop_glue-mod1[External]; //~ MONO_ITEM fn std::ptr::drop_glue::<mod1::LocalStruct> - shim(Some(mod1::LocalStruct)) @@ extern_drop_glue-fallback.cgu[External].
