# Research: sources/rust-clippy/tests/ui/implied_bounds_in_impls.rs

## Purpose
This UI test exercises `clippy::implied_bounds_in_impls` coverage for implied bounds in impls scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::implied_bounds_in_impls
- Functions: normal_deref, deref_derefmut, generics_implied, generics_implied_multi, generics_implied_multi2, generics_different, generics_same, f, default_generic_param1, default_generic_param2, my_iter, f2
- Structs: SomeStruct
- Traits: GenericTrait, GenericTrait2, GenericSubtrait, SomeTrait, Trait1, Trait2, Trait3, Trait4
- Impl blocks: GenericTrait<i32> for (), GenericTrait<i64> for (), GenericTrait2<V> for (), GenericSubtrait<(), i32, V> for (), GenericSubtrait<(), i64, V> for (), SomeStruct, SomeTrait for SomeStruct, Trait1<()> for ()
- API families used: collection APIs, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include issue11880, main, which group positive and negative lint examples.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::implied_bounds_in_impls)]; #![allow(dead_code)]; #![feature(impl_trait_in_assoc_type, type_alias_impl_trait)]
- Imports: std::ops::{Deref, DerefMut}; core::fmt::Debug

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::implied_bounds_in_impls, allowing the harness to run the focused scenario without external setup.
- Module declarations such as issue11422, issue11435 define local integration boundaries for item ordering and name resolution.

## Risks
- Main risk is diagnostic drift: adding or removing a lint trigger changes the UI baseline for this focused test.

## Test/Build Signals
- Source size: 200 lines, 5560 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::implied_bounds_in_impls)]; #![allow(dead_code)]; #![feature(impl_trait_in_assoc_type, type_alias_impl_trait)].
- Inline comments mark expected behavior, including: Only one bound, nothing to lint.; i32 != i64, GenericSubtrait<_, i64, _> does not imply GenericTrait<i32>, don't lint; i32 == i32, GenericSubtrait<_, i32, _> does imply GenericTrait<i32>, lint; Removing the `Clone` bound should include the `+` behind it in its remove suggestion; When the other trait has generics, it shouldn't add another pair of `<>`; Associated type `X` is specified, but `Y` is not, so only that associated type should be moved.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
