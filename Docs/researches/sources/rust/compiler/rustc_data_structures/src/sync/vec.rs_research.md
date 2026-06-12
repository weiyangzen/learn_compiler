# Research: sources/rust/compiler/rustc_data_structures/src/sync/vec.rs

## Purpose
This module provides append-only vector types that can be pushed through shared references and read concurrently by index.

## Important APIs/Data Structures
`AppendOnlyIndexVec<I: Idx, T: Copy>` wraps `elsa::sync::LockFreeFrozenVec<T>` and returns typed indices on push. `AppendOnlyVec<T: Copy>` wraps `parking_lot::RwLock<Vec<T>>` and exposes `push`, `get`, `iter`, `iter_enumerated`, `contains`, and `FromIterator`.

## Control Flow
Index-vector pushes delegate to the lock-free frozen vector and convert returned positions to `Idx`. The plain append-only vector takes a write lock to push and read locks to copy values by index. Iterators repeatedly call `get` from index zero until `None`.

## Dependencies
The module depends on `rustc_index::Idx`, `elsa`, `parking_lot`, and `PhantomData`.

## Integration Points
These structures support compiler registries/caches where entries are appended but never removed, making copied reads by stable index possible.

## Risks
`T: Copy` is required because reads return owned copies. `AppendOnlyVec` iterators acquire a read lock per item, which is simple but can be costly for long vectors. Concurrent iteration observes append progress until the first missing index.

## Test/Build Signals
No local tests are present; compile-time bounds and downstream users validate behavior.
