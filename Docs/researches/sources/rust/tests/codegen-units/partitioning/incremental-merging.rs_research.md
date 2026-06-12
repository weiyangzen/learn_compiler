# Research: sources/rust/tests/codegen-units/partitioning/incremental-merging.rs

## Purpose
- Codegen-unit partitioning test that checks how functions, statics, generics, drop glue, and inlined items are assigned to CGUs.
- It marks 4 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 4 expected diagnostic or known-failure markers.
- Source has 40 lines and lives in `sources/rust/tests/codegen-units/partitioning`.
- Detected 2 compiletest directive lines.
- Extracted 4 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `foo`: public function declared as `pub fn foo(a: u64) -> u64`.
- `foo`: public function declared as `pub fn foo(a: u64, b: u64) -> u64`.
- `foo`: public function declared as `pub fn foo(a: u64, b: u64, c: u64) -> u64`.
- `foo`: public function declared as `pub fn foo(a: u64, b: u64, c: u64, d: u64) -> u64`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags: -Copt-level=0 -Ccodegen-units=3`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags: -Copt-level=0 -Ccodegen-units=3.
- Mono-item checks: 4 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 4 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ incremental; //@ compile-flags: -Copt-level=0 -Ccodegen-units=3.
- Representative mono items: //~ MONO_ITEM fn aaa::foo @@ incremental_merging-aaa--incremental_merging-bbb[External]; //~ MONO_ITEM fn bbb::foo @@ incremental_merging-aaa--incremental_merging-bbb[External]; //~ MONO_ITEM fn ccc::foo @@ incremental_merging-ccc[External]; //~ MONO_ITEM fn ddd::foo @@ incremental_merging-ddd[External].
