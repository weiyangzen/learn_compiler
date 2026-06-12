# Research: sources/rust/compiler/rustc_index/src/vec.rs

## Purpose

This file implements `IndexVec<I, T>`, an owned `Vec<T>` wrapper that requires a typed `Idx` for element access and map-like storage.

## Important APIs/Data Structures

`IndexVec` contains a public raw `Vec<T>` plus `PhantomData`. Construction APIs include `new`, `from_raw`, `with_capacity`, `from_elem`, `from_elem_n`, and `from_fn_n`. Mutation and map-style APIs include `push`, `pop`, `drain`, `drain_enumerated`, `ensure_contains_elem`, `resize_to_elem`, and `IndexVec<I, Option<T>>::insert/get_or_insert_with/remove/contains`.

## Control Flow

`IndexVec` delegates storage operations to `Vec` and exposes typed indexing by dereferencing to `IndexSlice`. Push returns the next typed index before inserting. Grow helpers resize the raw vector until an index is valid. Enumerated iteration maps ordinary positions back into `I`.

## Dependencies

The file depends on `Idx`, `IndexSlice`, standard borrowing, deref, range, iterator, and optional nightly `rustc_serialize` traits.

## Integration Points

This is a foundational map container for compiler arenas and indexed domains. It is used by bit matrices, interval matrices, canonical variable collections, and many downstream rustc subsystems.

## Risks

`raw` is public, so callers can bypass typed-index invariants. Serialization only exists under `nightly`. `clone_from` and methods inherited from `IndexSlice` may panic if index assumptions are violated.

## Test/Build Signals

The local tests validate macro-generated index sizes and range iteration. Broader signals come from every crate that uses `IndexVec` as typed storage.
