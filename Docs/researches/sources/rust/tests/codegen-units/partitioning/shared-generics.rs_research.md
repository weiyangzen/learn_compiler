# Research: sources/rust/tests/codegen-units/partitioning/shared-generics.rs

## Purpose
- Codegen-unit partitioning test that checks how functions, statics, generics, drop glue, and inlined items are assigned to CGUs.
- It marks 2 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 2 expected diagnostic or known-failure markers.
- Source has 32 lines and lives in `sources/rust/tests/codegen-units/partitioning`.
- Detected 4 compiletest directive lines.
- Extracted 1 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `foo`: public function declared as `pub fn foo()`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags: -Zshare-generics=yes -Copt-level=0`
- `//@ aux-build:shared_generics_aux.rs`
- `extern crate shared_generics_aux`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Cross-crate behavior is explicit through `extern crate`, usually paired with an auxiliary source in the provided list.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ no-prefer-dynamic; //@ compile-flags: -Zshare-generics=yes -Copt-level=0; //@ aux-build:shared_generics_aux.rs.
- Mono-item checks: 2 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 2 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ no-prefer-dynamic; //@ incremental; //@ compile-flags: -Zshare-generics=yes -Copt-level=0; //@ aux-build:shared_generics_aux.rs.
- Representative mono items: //~ MONO_ITEM fn foo; //~ MONO_ITEM fn shared_generics_aux::generic_fn::<u16> @@ shared_generics_aux-in-shared_generics.volatile[External].
