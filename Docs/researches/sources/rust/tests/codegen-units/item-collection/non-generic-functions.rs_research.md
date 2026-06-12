# Research: sources/rust/tests/codegen-units/item-collection/non-generic-functions.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 12 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 12 expected diagnostic or known-failure markers.
- Source has 74 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 1 compiletest directive lines.
- Extracted 7 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `foo`: function declared as `fn foo()`.
- `bar`: function declared as `fn bar()`.
- `baz`: function declared as `fn baz()`.
- `bar`: function declared as `fn bar(&self)`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.
- `Struct`: data type declared as `struct Struct`.
- Implementation block `impl Struct` supplies methods, trait behavior, or monomorphization roots.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.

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
- Mono-item checks: 12 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 12 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code.
- Representative mono items: //~ MONO_ITEM fn foo; //~ MONO_ITEM fn foo::foo; //~ MONO_ITEM fn bar; //~ MONO_ITEM fn bar::baz; //~ MONO_ITEM fn Struct::foo.
