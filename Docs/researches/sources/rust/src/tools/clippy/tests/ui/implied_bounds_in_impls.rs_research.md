# Research: sources/rust/src/tools/clippy/tests/ui/implied_bounds_in_impls.rs

## Purpose
This Clippy UI test fixture exercises redundant implied trait bounds in impl items. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Only one bound, nothing to lint.; Deref implied by DerefMut; U is intentionally at a different "index" in GenericSubtrait than `T` is in GenericTrait,.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::implied_bounds_in_impls`.
- Rust lint/feature attributes also shape compilation: `dead_code`.
- Imports/modules used by the fixture: `use std::ops::{Deref, DerefMut};`, `mod issue11422 { use core::fmt::Debug;`, `mod issue11435 { // Associated type needs to be included on DoubleEndedIterator in the suggestion fn my_iter() -> impl Iterator<Item = u32> + DoubleEndedIterator { //~^ implied_bounds_in_impls 0..5 } // Removing the `Clone` bound should include the `+` behind it in its remove suggestion fn f() -> impl Copy + Clone { //~^ implied_bounds_in_impls 1 } trait Trait1<T> { type U;`.
- Local data types include `SomeStruct`, `GenericTrait`, `GenericTrait2`, `GenericSubtrait`, `SomeTrait`, `declarations`, `impls`, `Trait1`, `Trait2`, `has`.
- Implementation blocks cover `Deref<Target = T>`, `Deref<Target = T> + DerefMut<Target = T>`, `GenericTrait<i32> for ()`, `GenericTrait<i64> for ()`, `GenericTrait2<V> for ()`, `GenericSubtrait<(), i32, V> for ()`, `GenericSubtrait<(), i64, V> for ()`, `GenericTrait<W> + GenericSubtrait<U, W, U> //~^ implied_bounds_in_impls where (): GenericSubtrait<U, W, U>,`, `GenericTrait<i32> + GenericTrait2<V> + GenericSubtrait<(), i32, V>`, `GenericTrait<T> + GenericTrait2<V> + GenericSubtrait<(), T, V> //~^ implied_bounds_in_impls //~| implied_bounds_in_impls where (): GenericSubtrait<(), T, V> + GenericTrait<T>,`.
- Callable entry points and helpers include `normal_deref`, `deref_derefmut`, `generics_implied`, `generics_implied_multi`, `generics_implied_multi2`, `generics_different`, `generics_same`, `f`, `default_generic_param1`, `default_generic_param2`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.
- Direct dependency surface from imports/modules: `std::ops::{Deref, DerefMut}`, `mod issue11422 { core::fmt::Debug`, `mod issue11435 { // Associated type needs to be included on DoubleEndedIterator in the suggestion fn my_iter() -> impl Iterator<Item = u32> + DoubleEndedIterator { //~^ implied_bounds_in_impls 0..5 } // Removing the `Clone` bound should include the `+` behind it in its remove suggestion fn f() -> impl Copy + Clone { //~^ implied_bounds_in_impls 1 } trait Trait1<T> { type U`.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (23 marker-bearing lines), making span stability part of the contract.
- Auxiliary crates or modules connect this file to sibling test inputs.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.

## Test/Build Signals
- Source size: 200 lines, 171 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::implied_bounds_in_impls`.
- Inline annotations provide 23 local diagnostic expectations for stderr comparison.
