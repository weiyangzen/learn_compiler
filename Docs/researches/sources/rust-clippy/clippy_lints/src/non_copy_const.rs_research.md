# Research: sources/rust-clippy/clippy_lints/src/non_copy_const.rs

## Purpose
Detects constants containing interior mutability and borrows of such constants, where each use creates a fresh value rather than shared mutable state.

## Important APIs/Data Structures
`NonCopyConst` stores ignored type `DefId`s and a `freeze_tys` cache. `IsFreeze` models definitely freeze, maybe freeze, and definitely non-freeze. `BorrowSource` records where and why a borrow occurred. `ReplaceAssocFolder` helps trait-associated const checks.

## Control Flow
Type-based, const-eval, and HIR-init strategies are layered. Declaration checks run for item, trait, and impl constants by evaluating type/value/init expression freeze status. Borrow checks match const paths outside const contexts, then follow field/index projections and borrow-causing adjustments to prove a non-freeze value is borrowed before linting.

## Dependencies
Uses Clippy const evaluation, config `ignore_interior_mutability`, path lookup, macro backtraces, type folding, MIR const values, HIR const RHS extraction, trait resolution, and rustc `Freeze`/layout queries.

## Integration Points
Handles free consts, associated consts, trait defaults, trait impl resolution, and `thread_local!` special cases.

## Risks
This is intentionally conservative: it should warn only when interior mutability is definite. Const-eval failures, generics, unions, projections, and ignored types can all change outcomes.

## Test/Build Signals
Tests should cover `UnsafeCell`/atomics/cells, generic constants, enum variants, field/index projections, associated consts, trait impls, `thread_local!`, ignored types, and borrow adjustment notes.
