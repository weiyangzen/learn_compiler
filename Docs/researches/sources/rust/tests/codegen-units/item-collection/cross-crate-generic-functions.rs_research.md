# Research: sources/rust/tests/codegen-units/item-collection/cross-crate-generic-functions.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 5 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 5 expected diagnostic or known-failure markers.
- Source has 24 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 2 compiletest directive lines.
- Extracted 1 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.

## Dependencies
- `//@ compile-flags:-Clink-dead-code`
- `//@ aux-build:cgu_generic_function.rs`
- `extern crate cgu_generic_function`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Cross-crate behavior is explicit through `extern crate`, usually paired with an auxiliary source in the provided list.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags:-Clink-dead-code; //@ aux-build:cgu_generic_function.rs.
- Mono-item checks: 5 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 5 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code; //@ aux-build:cgu_generic_function.rs.
- Representative mono items: //~ MONO_ITEM fn start; //~ MONO_ITEM fn cgu_generic_function::bar::<u32>; //~ MONO_ITEM fn cgu_generic_function::foo::<u32>; //~ MONO_ITEM fn cgu_generic_function::bar::<u64>; //~ MONO_ITEM fn cgu_generic_function::foo::<u64>.
