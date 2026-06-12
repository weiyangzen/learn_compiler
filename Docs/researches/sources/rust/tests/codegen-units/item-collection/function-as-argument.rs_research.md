# Research: sources/rust/tests/codegen-units/item-collection/function-as-argument.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 11 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 11 expected diagnostic or known-failure markers.
- Source has 38 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 1 compiletest directive lines.
- Extracted 4 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `take_fn_once`: function declared as `fn take_fn_once<T1, T2, F: FnOnce(T1, T2)>(f: F, x: T1, y: T2)`.
- `function`: function declared as `fn function<T1, T2>(_: T1, _: T2)`.
- `take_fn_pointer`: function declared as `fn take_fn_pointer<T1, T2>(f: fn(T1, T2), x: T1, y: T2)`.
- `start`: public function declared as `pub fn start(_: isize, _: *const *const u8) -> isize`.

## Control Flow
- Execution enters `start` and then drives the local helper calls or language construct under test.

## Dependencies
- `//@ compile-flags:-Clink-dead-code -Zinline-mir=no`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags:-Clink-dead-code -Zinline-mir=no.
- Mono-item checks: 11 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 11 expected error/warning markers are embedded in comments.

## Local Notes
- Representative directives: //@ compile-flags:-Clink-dead-code -Zinline-mir=no.
- Representative mono items: //~ MONO_ITEM fn start; //~ MONO_ITEM fn take_fn_once::<u32, &str, fn(u32, &str) {function::<u32, &str>}>; //~ MONO_ITEM fn function::<u32, &str>; //~ MONO_ITEM fn <fn(u32, &str) {function::<u32, &str>} as std::ops::FnOnce<(u32, &str)>>::call_once - shim(fn(u32, &str) {function::<u32, &str>}); //~ MONO_ITEM fn take_fn_once::<char, f64, fn(char, f64) {function::<char, f64>}>.
