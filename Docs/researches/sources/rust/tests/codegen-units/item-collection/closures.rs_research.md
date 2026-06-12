# Research: sources/rust/tests/codegen-units/item-collection/closures.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 5 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 5 expected diagnostic or known-failure markers.
- Source has 18 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 2 compiletest directive lines.
- Extracted 3 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `async_fn`: async function declared as `pub async fn async_fn()`.
- `closure`: public function declared as `pub fn closure()`.
- `A`: trait/API contract declared as `trait A where [()`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Async lowering is part of the path, so futures, poll boundaries, or generated state machines affect the result.

## Dependencies
- `//@ compile-flags: -Clink-dead-code --crate-type=lib`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.
- Async lowering introduces generated types and state machines that can shift spans, symbols, and coverage regions.

## Test/Build Signals
- Directives: //@ edition: 2021; //@ compile-flags: -Clink-dead-code --crate-type=lib.
- Mono-item checks: 5 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 5 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ edition: 2021; //@ compile-flags: -Clink-dead-code --crate-type=lib.
- Representative mono items: //~ MONO_ITEM fn async_fn @@; //~ MONO_ITEM fn async_fn::{closure#0} @@; //~ MONO_ITEM fn closure @@; //~ MONO_ITEM fn closure::{closure#0} @@; //~ MONO_ITEM fn A::{constant#0}::{closure#0} @@.
