# Research: sources/rust/tests/codegen-units/item-collection/non-generic-drop-glue.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 7 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 7 expected diagnostic or known-failure markers.
- Source has 50 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 2 compiletest directive lines.
- Extracted 8 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `drop`: function declared as `fn drop(&mut self)`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.
- `StructWithDrop`: data type declared as `struct StructWithDrop`.
- `StructNoDrop`: data type declared as `struct StructNoDrop`.
- `EnumWithDrop`: data type declared as `enum EnumWithDrop`.
- `EnumNoDrop`: data type declared as `enum EnumNoDrop`.
- Implementation block `impl Drop for StructWithDrop` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl Drop for EnumWithDrop` supplies methods, trait behavior, or monomorphization roots.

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
- Mono-item checks: 7 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 7 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code; //@ compile-flags: -O.
- Representative mono items: //~ MONO_ITEM fn std::ptr::drop_glue::<StructWithDrop> - shim(Some(StructWithDrop)) @@ non_generic_drop_glue-cgu.0[Internal]; //~ MONO_ITEM fn <StructWithDrop as std::ops::Drop>::drop; //~ MONO_ITEM fn <StructWithDrop as std::ops::Drop>::pin_drop; //~ MONO_ITEM fn std::ptr::drop_glue::<EnumWithDrop> - shim(Some(EnumWithDrop)) @@ non_generic_drop_glue-cgu.0[Internal]; //~ MONO_ITEM fn <EnumWithDrop as std::ops::Drop>::drop.
