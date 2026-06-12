# Research: sources/rust/tests/codegen-units/item-collection/opaque-return-impls.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 23 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 23 expected diagnostic or known-failure markers.
- Source has 89 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 4 compiletest directive lines.
- Extracted 17 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `test_func`: function declared as `fn test_func(&self)`.
- `foo`: public function declared as `pub fn foo() -> impl TestTrait`.
- `test_func2`: function declared as `fn test_func2(&self)`.
- `foo2`: public function declared as `pub fn foo2() -> Box<dyn TestTrait2>`.
- `new`: function declared as `fn new() -> Counter`.
- `next`: function declared as `fn next(&mut self) -> Option<Self::Item>`.
- `foo3`: public function declared as `pub fn foo3() -> Box<dyn Iterator<Item = usize>>`.
- `TestTrait`: trait/API contract declared as `trait TestTrait`.
- `TestStruct`: data type declared as `struct TestStruct`.
- `TestTrait2`: trait/API contract declared as `trait TestTrait2`.
- `TestStruct2`: data type declared as `struct TestStruct2`.
- `Counter`: data type declared as `struct Counter`.
- Additional declarations are present; the report samples the first 12 of 17 extracted declarations.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Conditional paths are present and are important for coverage, diagnostics, or codegen shape.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ only-x86_64-unknown-linux-gnu`
- `//@ compile-flags: -C panic=abort -Zinline-mir=no -Copt-level=0 -Zcross-crate-inline-threshold=never -Zmir-opt-level=0 -Cno-prepopulate-passes`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.
- Macro expansion may move spans and names away from the visible source locations asserted by the test.

## Test/Build Signals
- Directives: //@ only-x86_64-unknown-linux-gnu; //@ compile-flags: -C panic=abort -Zinline-mir=no -Copt-level=0 -Zcross-crate-inline-threshold=never -Zmir-opt-level=0 -Cno-prepopulate-passes; //@ no-prefer-dynamic; //@ edition:2024.
- Mono-item checks: 23 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 23 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ only-x86_64-unknown-linux-gnu; //@ compile-flags: -C panic=abort -Zinline-mir=no -Copt-level=0 -Zcross-crate-inline-threshold=never -Zmir-opt-level=0 -Cno-prepopulate-passes; //@ no-prefer-dynamic; //@ edition:2024.
- Representative mono items: //~ MONO_ITEM fn foo; //~ MONO_ITEM fn <TestStruct as TestTrait>::test_func; //~ MONO_ITEM fn <TestStruct2 as TestTrait2>::test_func2; //~ MONO_ITEM fn foo2; //~ MONO_ITEM fn std::alloc::Global::alloc_impl_runtime.
