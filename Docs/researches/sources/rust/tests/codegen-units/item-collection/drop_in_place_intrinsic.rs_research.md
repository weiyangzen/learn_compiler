# Research: sources/rust/tests/codegen-units/item-collection/drop_in_place_intrinsic.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 8 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 8 expected diagnostic or known-failure markers.
- Source has 37 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 3 compiletest directive lines.
- Extracted 5 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `drop`: function declared as `fn drop(&mut self)`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.
- `drop_slice_in_place`: function declared as `fn drop_slice_in_place(x: &[StructWithDtor])`.
- `StructWithDtor`: data type declared as `struct StructWithDtor(u32)`.
- Implementation block `impl Drop for StructWithDtor` supplies methods, trait behavior, or monomorphization roots.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.
- Unsafe operations are intentionally present and make backend lowering or validity assumptions part of the test surface.

## Dependencies
- `//@ compile-flags:-Clink-dead-code`
- `//@ compile-flags:-Zinline-mir=no`
- `//@ compile-flags: -O`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- Unsafe code or inline assembly can depend on target-specific validity and backend details.
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags:-Clink-dead-code; //@ compile-flags:-Zinline-mir=no; //@ compile-flags: -O.
- Mono-item checks: 8 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 8 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code; //@ compile-flags:-Zinline-mir=no; //@ compile-flags: -O.
- Representative mono items: //~ MONO_ITEM fn std::ptr::drop_glue::<StructWithDtor> - shim(Some(StructWithDtor)) @@ drop_in_place_intrinsic-cgu.0[Internal]; //~ MONO_ITEM fn <StructWithDtor as std::ops::Drop>::drop; //~ MONO_ITEM fn <StructWithDtor as std::ops::Drop>::pin_drop; //~ MONO_ITEM fn start; //~ MONO_ITEM fn std::ptr::drop_glue::<[StructWithDtor; 2]> - shim(Some([StructWithDtor; 2])) @@ drop_in_place_intrinsic-cgu.0[Internal].
