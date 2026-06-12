# Research: sources/rust/tests/codegen-units/item-collection/statics-and-consts.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 6 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 6 expected diagnostic or known-failure markers.
- Source has 54 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 1 compiletest directive lines.
- Extracted 7 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `foo`: function declared as `fn foo()`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.
- `STATIC1`: compile-time/global item declared as `static STATIC1: i64 = { const STATIC1_CONST1: i64 = 2;`.
- `CONST1`: compile-time/global item declared as `const CONST1: i64 = { const CONST1_1: i64 = { const CONST1_1_1: i64 = 2;`.
- `CONST2`: compile-time/global item declared as `const CONST2: i64 = 0;`.
- `STATIC2`: compile-time/global item declared as `static STATIC2: i64 = CONST2;`.
- `CONST2`: compile-time/global item declared as `const CONST2: i64 = 1;`.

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
- Mono-item checks: 6 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 6 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code.
- Representative mono items: //~ MONO_ITEM fn start; //~ MONO_ITEM static STATIC1; //~ MONO_ITEM fn foo; //~ MONO_ITEM static foo::STATIC2.
