# Research: sources/rust/tests/codegen-units/partitioning/local-transitive-inlining.rs

## Purpose
- Codegen-unit partitioning test that checks how functions, statics, generics, drop glue, and inlined items are assigned to CGUs.
- It marks 4 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 4 expected diagnostic or known-failure markers.
- Source has 41 lines and lives in `sources/rust/tests/codegen-units/partitioning`.
- Detected 2 compiletest directive lines.
- Extracted 4 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `inlined_function`: public function declared as `pub fn inlined_function()`.
- `foo`: public function declared as `pub fn foo()`.
- `bar`: public function declared as `pub fn bar()`.
- `baz`: public function declared as `pub fn baz()`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Conditional paths are present and are important for coverage, diagnostics, or codegen shape.

## Dependencies
- `//@ compile-flags: -Copt-level=0`
- `mod inline {`
- `use super::inline`
- `use super::direct_user`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags: -Copt-level=0.
- Mono-item checks: 4 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 4 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ incremental; //@ compile-flags: -Copt-level=0.
- Representative mono items: //~ MONO_ITEM fn inline::inlined_function @@ local_transitive_inlining-indirect_user[Internal]; //~ MONO_ITEM fn direct_user::foo @@ local_transitive_inlining-indirect_user[Internal]; //~ MONO_ITEM fn indirect_user::bar @@ local_transitive_inlining-indirect_user[External]; //~ MONO_ITEM fn non_user::baz @@ local_transitive_inlining-non_user[External].
