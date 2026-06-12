# Research: sources/rust/compiler/rustc_data_structures/src/steal.rs

## Purpose
`Steal<T>` supports query values that are produced immutably but later consumed exactly once for in-place transformation, such as MIR bodies.

## Important APIs/Data Structures
`Steal<T>` stores `RwLock<Option<T>>`. APIs include `new`, `borrow`, `risky_hack_borrow_mut`, `steal`, `is_stolen`, and a `StableHash` implementation that hashes the borrowed value.

## Control Flow
`borrow` acquires a read lock and panics if the option is empty. `steal` requires an uncontended write lock through `try_write`, takes the value, and panics if already stolen. The risky mutable borrow exposes a write guard without consuming the value.

## Dependencies
The module depends on sync guard mapping types from `crate::sync` and stable hashing traits.

## Integration Points
Query systems can store `Steal` values to model linear consumption while preserving ordinary read access until the steal occurs.

## Risks
Reading after steal panics. `risky_hack_borrow_mut` can break query immutability and incremental compilation assumptions. `is_stolen` is lint-marked because it leaks state not tracked by queries.

## Test/Build Signals
No local tests are present; behavior is exercised by query users and panic paths in compiler tests.
