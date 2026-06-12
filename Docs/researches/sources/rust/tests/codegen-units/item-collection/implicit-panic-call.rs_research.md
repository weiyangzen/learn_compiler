# Research: sources/rust/tests/codegen-units/item-collection/implicit-panic-call.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- It marks 4 expected monomorphization/item-collection entries with `MONO_ITEM` annotations.
- It carries 4 expected diagnostic or known-failure markers.
- Source has 71 lines and lives in `sources/rust/tests/codegen-units/item-collection`.
- Detected 1 compiletest directive lines.
- Extracted 15 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `panic_div_zero`: function declared as `fn panic_div_zero() -> !`.
- `panic_div_overflow`: function declared as `fn panic_div_overflow() -> !`.
- `div`: function declared as `fn div(self, rhs: Rhs) -> Self::Output`.
- `div`: function declared as `fn div(self, rhs: i32) -> i32`.
- `foo`: public function declared as `pub fn foo()`.
- `Location`: data type declared as `struct Location<'a>`.
- `PointeeSized`: trait/API contract declared as `pub trait PointeeSized`.
- `MetaSized`: trait/API contract declared as `pub trait MetaSized: PointeeSized`.
- `Sized`: trait/API contract declared as `pub trait Sized: MetaSized`.
- `Copy`: trait/API contract declared as `trait Copy`.
- `Freeze`: trait/API contract declared as `trait Freeze`.
- `Div`: trait/API contract declared as `trait Div<Rhs`.
- Additional declarations are present; the report samples the first 12 of 15 extracted declarations.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags: -Zcross-crate-inline-threshold=never`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- The codegen-units item collector consumes `MONO_ITEM` annotations to compare expected and discovered mono items.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags: -Zcross-crate-inline-threshold=never.
- Mono-item checks: 4 annotations describe expected item collection or partitioning behavior.
- Diagnostics: 4 expected error/warning markers are embedded in comments.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.
- The crate opts out of the normal standard library surface, making build assumptions narrower than ordinary Rust code.

## Local Notes
- Representative directives: //@ compile-flags: -Zcross-crate-inline-threshold=never.
- Representative mono items: //~ MONO_ITEM fn foo; //~ MONO_ITEM fn <i32 as Div>::div; //~ MONO_ITEM fn panic_div_zero; //~ MONO_ITEM fn panic_div_overflow.
