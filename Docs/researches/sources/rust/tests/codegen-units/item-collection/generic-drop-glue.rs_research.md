# Research: sources/rust/tests/codegen-units/item-collection/generic-drop-glue.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 13 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 13 expected diagnostic or known-failure markers.
- Source has 90 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 2 compiletest directive lines.
- Extracted 11 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `drop`: function declared as `fn drop(&mut self)`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.
- `StructWithDrop`: data type declared as `struct StructWithDrop<T1, T2>`.
- `StructNoDrop`: data type declared as `struct StructNoDrop<T1, T2>`.
- `EnumWithDrop`: data type declared as `enum EnumWithDrop<T1, T2>`.
- `EnumNoDrop`: data type declared as `enum EnumNoDrop<T1, T2>`.
- `NonGenericNoDrop`: data type declared as `struct NonGenericNoDrop(#[allow(dead_code)] i32)`.
- `NonGenericWithDrop`: data type declared as `struct NonGenericWithDrop(#[allow(dead_code)] i32)`.
- Implementation block `impl<T1, T2> Drop for StructWithDrop<T1, T2>` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl<T1, T2> Drop for EnumWithDrop<T1, T2>` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl Drop for NonGenericWithDrop` supplies methods, trait behavior, or monomorphization roots.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.
- Match expressions introduce multiple arms that the test expects the compiler to handle distinctly.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags:-Clink-dead-code`
- `//@ compile-flags: -O`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags:-Clink-dead-code; //@ compile-flags: -O.
- Mono-item checks: 13 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 13 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code; //@ compile-flags: -O.
- Representative mono items: //~ MONO_ITEM fn std::ptr::drop_glue::<NonGenericWithDrop> - shim(Some(NonGenericWithDrop)) @@ generic_drop_glue-cgu.0[Internal]; //~ MONO_ITEM fn <NonGenericWithDrop as std::ops::Drop>::drop; //~ MONO_ITEM fn <NonGenericWithDrop as std::ops::Drop>::pin_drop; //~ MONO_ITEM fn start; //~ MONO_ITEM fn std::ptr::drop_glue::<StructWithDrop<i8, char>> - shim(Some(StructWithDrop<i8, char>)) @@ generic_drop_glue-cgu.0[Internal].
