# Research: sources/rust/tests/ui/delegation/generics/impl-trait-to-trait-method-pass.rs

## Purpose
This run-pass test verifies trait impls can delegate methods to trait methods, including same-trait delegation and delegation to a helper trait with different generic parameters.

## Important APIs/Data Structures
`same_trait::MapOuter<I, F>` wraps `std::iter::Map<I, F>` and delegates `Iterator::{next, fold}` to `self.inner`. `another_trait::Zip<A, B>` implements helper `ZipImpl<A, B>` and delegates `Iterator::next` to `ZipImpl::next`.

## Control Flow
`main()` folds a mapped iterator through `MapOuter` and iterates a custom `Zip` over two vectors.

## Dependencies
It uses `fn_delegation`, `std::iter::{Iterator, Map}`, associated types, closures, and iterator adapters.

## Integration Points
The file exercises delegation in trait impls where associated types and method generics must line up with `Iterator`.

## Risks
The `ZipImpl::next` delegation relies on parameters inherited from `Iterator::next`, not helper trait parameters; changing that rule could introduce unconstrained parameter errors.

## Test/Build Signals
Expected signal is run-pass with fold result `12` and zip results `Some((&1, &4))`, `Some((&2, &5))`.
