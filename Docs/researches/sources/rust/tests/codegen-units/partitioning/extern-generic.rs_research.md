# Research: sources/rust/tests/codegen-units/partitioning/extern-generic.rs

## Purpose
- Codegen-unit partitioning test that checks how functions, statics, generics, drop glue, and inlined items are assigned to CGUs.
- It marks 5 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 5 expected diagnostic or known-failure markers.
- Source has 36 lines and lives in `sources/rust/tests/codegen-units/partitioning`.
- Detected 3 compiletest directive lines.
- Extracted 1 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `user`: public function declared as `pub fn user()`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.

## Dependencies
- `//@ compile-flags: -Copt-level=0`
- `//@ aux-build:cgu_generic_function.rs`
- `extern crate cgu_generic_function`
- `use cgu_generic_function`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.
- Cross-crate behavior is explicit through `extern crate`, usually paired with an auxiliary source in the provided list.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags: -Copt-level=0; //@ aux-build:cgu_generic_function.rs.
- Mono-item checks: 5 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 5 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ incremental; //@ compile-flags: -Copt-level=0; //@ aux-build:cgu_generic_function.rs.
- Representative mono items: //~ MONO_ITEM fn user @@ extern_generic[External]; //~ MONO_ITEM fn mod1::user @@ extern_generic-mod1[External]; //~ MONO_ITEM fn mod1::mod1::user @@ extern_generic-mod1-mod1[External]; //~ MONO_ITEM fn cgu_generic_function::foo::<&str> @@ cgu_generic_function-in-extern_generic.volatile[External]; //~ MONO_ITEM fn cgu_generic_function::bar::<&str> @@ cgu_generic_function-in-extern_generic.volatile[External].
