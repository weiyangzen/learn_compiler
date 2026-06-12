# Research: sources/rust/src/tools/clippy/clippy_lints/src/non_copy_const.rs

## Purpose
Implements `DECLARE_INTERIOR_MUTABLE_CONST` and `BORROW_INTERIOR_MUTABLE_CONST`, warning about named constants whose values contain interior mutability and about borrowing such constants.

## Important APIs/data structures
`NonCopyConst` stores ignored type `DefId`s and a `freeze_tys` cache. `IsFreeze` classifies types/values as definitely freeze, maybe freeze, or definitely non-freeze. `BorrowCause` and `BorrowSource` describe how a borrow was introduced. `ReplaceAssocFolder` substitutes trait-associated projections when checking impl-associated constants.

## Control flow
Declaration checks run for items, trait items, and impl items. They first use type-level freeze analysis, then const-eval value inspection, then HIR initializer tracing. Borrow checks inspect constant path uses outside const contexts and follow projections, autoderef/autoborrow adjustments, fields, indexes, and initializer/value structure until a definite non-freeze borrow is found.

## Dependencies
Uses const evaluation, MIR `ConstValue` destructuring, HIR const RHS conversion, type normalization, `UnsafeCell` detection, trait `Sync`, macro backtraces for `thread_local!`, and Clippy config `ignore_interior_mutability`.

## Integration points
Runs as a late lint over const declarations and expressions. It bridges use-site generic arguments with definition-site typeck data to analyze generic and associated constants.

## Risks
This is deliberately conservative: it should only lint definite interior mutability. Const-eval failures, generics, associated constants, arrays with dynamic indexes, unions, ignored types, and public APIs with private fields all create complex false-negative or configured false-positive cases.

## Test/build signals
Tests should cover `UnsafeCell`, atomics, `Cell`, nested structs/enums/arrays/tuples, generic consts, associated consts, trait impl consts, projections, auto-borrows, deref/index calls, ignored types, `thread_local!`, and const contexts.
