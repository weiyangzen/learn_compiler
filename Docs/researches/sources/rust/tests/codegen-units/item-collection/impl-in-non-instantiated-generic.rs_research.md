# Research: sources/rust/tests/codegen-units/item-collection/impl-in-non-instantiated-generic.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 2 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 2 expected diagnostic or known-failure markers.
- Source has 27 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 1 compiletest directive lines.
- Extracted 5 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `foo`: function declared as `fn foo(&self)`.
- `generic_function`: public function declared as `pub fn generic_function<T>(x: T) -> (T, i32)`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.
- `SomeTrait`: trait/API contract declared as `trait SomeTrait`.
- Implementation block `impl SomeTrait for i64` supplies methods, trait behavior, or monomorphization roots.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags:-Clink-dead-code`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags:-Clink-dead-code.
- Mono-item checks: 2 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 2 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code.
- Representative mono items: //~ MONO_ITEM fn generic_function::<impl SomeTrait for i64>::foo; //~ MONO_ITEM fn start.
