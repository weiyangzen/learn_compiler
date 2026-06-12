# Research: sources/rust/tests/codegen-units/partitioning/statics.rs

## Purpose
- Codegen-unit partitioning test that checks how functions, statics, generics, drop glue, and inlined items are assigned to CGUs.
- It marks 10 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 10 expected diagnostic or known-failure markers.
- Source has 39 lines and lives in `sources/rust/tests/codegen-units/partitioning`.
- Detected 2 compiletest directive lines.
- Extracted 3 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `function`: public function declared as `pub fn function()`.
- `FOO`: compile-time/global item declared as `static FOO: u32 = 0;`.
- `BAR`: compile-time/global item declared as `static BAR: u32 = 0;`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.

## Dependencies
- `//@ compile-flags: -Copt-level=0`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags: -Copt-level=0.
- Mono-item checks: 10 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 10 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ incremental; //@ compile-flags: -Copt-level=0.
- Representative mono items: //~ MONO_ITEM static FOO @@ statics[Internal]; //~ MONO_ITEM static BAR @@ statics[Internal]; //~ MONO_ITEM fn function @@ statics[External]; //~ MONO_ITEM static function::FOO @@ statics[Internal]; //~ MONO_ITEM static function::BAR @@ statics[Internal].
