# Research: sources/rust/tests/codegen-units/partitioning/regular-modules.rs

## Purpose
- Codegen-unit partitioning test that checks how functions, statics, generics, drop glue, and inlined items are assigned to CGUs.
- It marks 21 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 21 expected diagnostic or known-failure markers.
- Source has 71 lines and lives in `sources/rust/tests/codegen-units/partitioning`.
- Detected 2 compiletest directive lines.
- Extracted 3 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `foo`: public function declared as `pub fn foo()`.
- `bar`: public function declared as `pub fn bar()`.
- `BAZ`: compile-time/global item declared as `pub static BAZ: u64 = 0;`.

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
- Mono-item checks: 21 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 21 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ incremental; //@ compile-flags: -Copt-level=0.
- Representative mono items: //~ MONO_ITEM fn foo @@ regular_modules[External]; //~ MONO_ITEM fn bar @@ regular_modules[External]; //~ MONO_ITEM static BAZ @@ regular_modules[External]; //~ MONO_ITEM fn mod1::foo @@ regular_modules-mod1[External]; //~ MONO_ITEM fn mod1::bar @@ regular_modules-mod1[External].
