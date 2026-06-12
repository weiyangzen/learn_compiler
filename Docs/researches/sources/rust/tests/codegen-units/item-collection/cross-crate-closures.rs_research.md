# Research: sources/rust/tests/codegen-units/item-collection/cross-crate-closures.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 5 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 5 expected diagnostic or known-failure markers.
- Source has 27 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 2 compiletest directive lines.
- Extracted 1 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `main`: function declared as `extern "C" fn main(_: core::ffi::c_int, _: *const *const u8) -> core::ffi::c_int`.

## Control Flow
- Execution enters `main` and then drives the local helper calls or language construct under test.
- Conditional paths are present and are important for coverage, diagnostics, or codegen shape.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags:-Clink-dead-code -Zinline-mir=no`
- `//@ aux-build:cgu_extern_closures.rs`
- `extern crate cgu_extern_closures`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Cross-crate behavior is explicit through `extern crate`, usually paired with an auxiliary source in the provided list.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags:-Clink-dead-code -Zinline-mir=no; //@ aux-build:cgu_extern_closures.rs.
- Mono-item checks: 5 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 5 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code -Zinline-mir=no; //@ aux-build:cgu_extern_closures.rs.
- Representative mono items: //~ MONO_ITEM fn main @@ cross_crate_closures-cgu.0[External]; //~ MONO_ITEM fn cgu_extern_closures::inlined_fn @@ cross_crate_closures-cgu.0[External]; //~ MONO_ITEM fn cgu_extern_closures::inlined_fn::{closure#0} @@ cross_crate_closures-cgu.0[External]; //~ MONO_ITEM fn cgu_extern_closures::inlined_fn_generic::<i32> @@ cross_crate_closures-cgu.0[External]; //~ MONO_ITEM fn cgu_extern_closures::inlined_fn_generic::<i32>::{closure#0} @@ cross_crate_closures-cgu.0[External].
