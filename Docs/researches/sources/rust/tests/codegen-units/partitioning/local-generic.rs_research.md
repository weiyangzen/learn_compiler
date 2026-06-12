# Research: sources/rust/tests/codegen-units/partitioning/local-generic.rs

## Purpose
- Codegen-unit partitioning test that checks how functions, statics, generics, drop glue, and inlined items are assigned to CGUs.
- It marks 8 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 8 expected diagnostic or known-failure markers.
- Source has 47 lines and lives in `sources/rust/tests/codegen-units/partitioning`.
- Detected 2 compiletest directive lines.
- Extracted 2 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `generic`: public function declared as `pub fn generic<T>(x: T) -> T`.
- `user`: public function declared as `pub fn user()`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.

## Dependencies
- `//@ compile-flags: -Copt-level=0`
- `use super::generic`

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
- Representative mono items: //~ MONO_ITEM fn generic::<u32> @@ local_generic.volatile[External]; //~ MONO_ITEM fn generic::<u64> @@ local_generic.volatile[External]; //~ MONO_ITEM fn generic::<char> @@ local_generic.volatile[External]; //~ MONO_ITEM fn generic::<&str> @@ local_generic.volatile[External]; //~ MONO_ITEM fn user @@ local_generic[External].
