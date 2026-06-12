# Research: sources/rust/compiler/rustc_data_structures/src/intern.rs

## Purpose
`Interned<'a, T>` wraps a reference known by convention to point at a unique interned value. This allows equality and ordinary hashing to use pointer identity while stable hashing still hashes the value contents.

## Important APIs/Data Structures
The tuple struct contains `pub &'a T` plus a private zero-sized token, preventing direct construction outside the module. `new_unchecked` is the public constructor. Implementations include `Copy`, `Clone`, `Deref`, pointer-based `PartialEq`/`Eq`/`Hash`, content-based ordering for non-identical pointers, `StableHash`, and `Debug`.

## Control Flow
Equality is a single `ptr::eq` comparison. `Ord` and `PartialOrd` first check pointer equality and otherwise delegate to the underlying value, with debug assertions that distinct interned pointers do not compare equal.

## Dependencies
The module uses standard pointer, formatting, hashing, and ordering APIs plus `crate::stable_hash`.

## Integration Points
Interned values are used where compiler arenas or interner tables guarantee canonical allocation. `marker.rs` adds dynamic thread-safety trait coverage for `Interned<'a, T>` when `T` is dynamically sync.

## Risks
`new_unchecked` is safe but semantically unchecked: violating uniqueness causes incorrect equality and hashing behavior. Ordering can panic in debug builds if two different allocations compare equal by value.

## Test/Build Signals
The adjacent tests deliberately create equal-content/different-address values to document pointer identity behavior and verify ordering avoids underlying equality checks for identical pointers.
