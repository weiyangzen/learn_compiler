# Research: sources/rust/tests/codegen-units/item-collection/async-fn-impl.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 2 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 2 expected diagnostic or known-failure markers.
- Source has 10 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 2 compiletest directive lines.
- Extracted 1 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `async_fn`: async function declared as `pub async fn async_fn(x: u64) -> bool`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Async lowering is part of the path, so futures, poll boundaries, or generated state machines affect the result.
- Unsafe operations are intentionally present and make backend lowering or validity assumptions part of the test surface.

## Dependencies
- `//@ compile-flags: --crate-type=lib`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- Unsafe code or inline assembly can depend on target-specific validity and backend details.
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.
- Async lowering introduces generated types and state machines that can shift spans, symbols, and coverage regions.

## Test/Build Signals
- Directives: //@ edition: 2024; //@ compile-flags: --crate-type=lib.
- Mono-item checks: 2 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 2 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ edition: 2024; //@ compile-flags: --crate-type=lib.
- Representative mono items: //~ MONO_ITEM fn async_fn @@; //~ MONO_ITEM fn async_fn::{closure#0} @@.
