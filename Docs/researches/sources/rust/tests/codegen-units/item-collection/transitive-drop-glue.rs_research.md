# Research: sources/rust/tests/codegen-units/item-collection/transitive-drop-glue.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 14 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 14 expected diagnostic or known-failure markers.
- Source has 46 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 2 compiletest directive lines.
- Extracted 10 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `drop`: function declared as `fn drop(&mut self)`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.
- `Root`: data type declared as `struct Root(#[allow(dead_code)] Intermediate)`.
- `Intermediate`: data type declared as `struct Intermediate(#[allow(dead_code)] Leaf)`.
- `Leaf`: data type declared as `struct Leaf`.
- `RootGen`: data type declared as `struct RootGen<T>(#[allow(dead_code)] IntermediateGen<T>)`.
- `IntermediateGen`: data type declared as `struct IntermediateGen<T>(#[allow(dead_code)] LeafGen<T>)`.
- `LeafGen`: data type declared as `struct LeafGen<T>(#[allow(dead_code)] T)`.
- Implementation block `impl Drop for Leaf` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl<T> Drop for LeafGen<T>` supplies methods, trait behavior, or monomorphization roots.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.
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
- Mono-item checks: 14 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 14 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code; //@ compile-flags: -O.
- Representative mono items: //~ MONO_ITEM fn std::ptr::drop_glue::<Root> - shim(Some(Root)) @@ transitive_drop_glue-cgu.0[Internal]; //~ MONO_ITEM fn std::ptr::drop_glue::<Intermediate> - shim(Some(Intermediate)) @@ transitive_drop_glue-cgu.0[Internal]; //~ MONO_ITEM fn std::ptr::drop_glue::<Leaf> - shim(Some(Leaf)) @@ transitive_drop_glue-cgu.0[Internal]; //~ MONO_ITEM fn <Leaf as std::ops::Drop>::drop; //~ MONO_ITEM fn <Leaf as std::ops::Drop>::pin_drop.
