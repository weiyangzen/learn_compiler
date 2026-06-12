# Research: sources/rust/tests/codegen-units/item-collection/non-generic-closures.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 19 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 19 expected diagnostic or known-failure markers.
- Source has 79 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 1 compiletest directive lines.
- Extracted 10 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `temporary`: function declared as `fn temporary()`.
- `assigned_to_variable_but_not_executed`: function declared as `fn assigned_to_variable_but_not_executed()`.
- `assigned_to_variable_executed_indirectly`: function declared as `fn assigned_to_variable_executed_indirectly()`.
- `assigned_to_variable_executed_directly`: function declared as `fn assigned_to_variable_executed_directly()`.
- `with_drop`: function declared as `fn with_drop(v: PresentDrop)`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.
- `run_closure`: function declared as `fn run_closure(f: &Fn(i32))`.
- `drop`: function declared as `fn drop(&mut self)`.
- `PresentDrop`: data type declared as `struct PresentDrop`.
- Implementation block `impl Drop for PresentDrop` supplies methods, trait behavior, or monomorphization roots.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags:-Clink-dead-code -Zinline-mir=no -O`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags:-Clink-dead-code -Zinline-mir=no -O.
- Mono-item checks: 19 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 19 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code -Zinline-mir=no -O.
- Representative mono items: //~ MONO_ITEM fn temporary @@ non_generic_closures-cgu.0[External]; //~ MONO_ITEM fn temporary::{closure#0} @@ non_generic_closures-cgu.0[External]; //~ MONO_ITEM fn assigned_to_variable_but_not_executed @@ non_generic_closures-cgu.0[External]; //~ MONO_ITEM fn assigned_to_variable_but_not_executed::{closure#0}; //~ MONO_ITEM fn assigned_to_variable_executed_indirectly @@ non_generic_closures-cgu.0[External].
