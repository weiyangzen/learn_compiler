# Research: sources/rust/tests/codegen-units/item-collection/auxiliary/cgu_export_trait_method.rs

## Purpose
- Codegen-unit item collection test that constrains which monomorphized items are discovered for translation.
- Source has 44 lines and lives in `sources/rust/tests/codegen-units/item-collection/auxiliary`.
- Detected 1 compiletest directive lines.
- Extracted 9 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `without_self`: function declared as `fn without_self() -> u32`.
- `without_self_default`: function declared as `fn without_self_default() -> u32`.
- `with_default_impl`: function declared as `fn with_default_impl(self) -> Self`.
- `with_default_impl_generic`: function declared as `fn with_default_impl_generic<T>(self, x: T) -> (Self, T)`.
- `without_default_impl`: function declared as `fn without_default_impl(x: u32) -> (Self, u32)`.
- `without_default_impl_generic`: function declared as `fn without_default_impl_generic<T>(x: T) -> (Self, T)`.
- `Trait`: trait/API contract declared as `pub trait Trait: Sized`.
- Implementation block `impl Trait for char` supplies methods, trait behavior, or monomorphization roots.
- Implementation block `impl Trait for u32` supplies methods, trait behavior, or monomorphization roots.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags: -Copt-level=0`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- CGU item expectations are brittle against inlining, monomorphization, symbol naming, and partitioning algorithm changes.

## Test/Build Signals
- Directives: //@ compile-flags: -Copt-level=0.

## Local Notes
- Representative directives: //@ compile-flags: -Copt-level=0.
