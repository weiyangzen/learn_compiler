# Research: sources/rust/src/tools/rust-analyzer/crates/stdx/src/anymap.rs

## Purpose
This file provides a compact, vendored type-indexed map that stores at most one value per concrete type. It is a tailored subset of the `anymap` crate.

## Important APIs and Data Structures
`TypeIdHasher` hashes `TypeId` values cheaply. `RawMap<A>` is a `HashMap<TypeId, Box<A>, BuildHasherDefault<TypeIdHasher>>`. `Map<A>` and `AnyMap` provide typed storage. `Entry`, `OccupiedEntry`, and `VacantEntry` support insertion. `Downcast` and `IntoBox` abstract trait-object downcasting and boxing.

## Control Flow
`Map::get<T>` hashes `TypeId::of::<T>` and unsafely downcasts the stored box. `entry<T>` exposes occupied/vacant entry handling. `or_insert_with` inserts the default value only if the type key is vacant. Macro-generated impls support `Any`, `Any + Send`, and `Any + Send + Sync`.

## Dependencies
It depends on `core::any`, `core::hash`, `std::collections::hash_map`, and unsafe pointer casts for unchecked downcasting.

## Integration Points
This utility can store extension data or heterogeneous per-type state without adding dependencies. It mirrors the API shape of `anymap` enough for rust-analyzer needs.

## Risks
Unchecked downcasts rely on the invariant that each `TypeId` key stores the matching type. `TypeIdHasher` assumes TypeId hashes as one `u64`; debug builds assert this, while release would degrade if the assumption changed.

## Test/Build Signals
Unit tests verify Send/Sync/Debug varieties and that `TypeIdHasher` handles representative type IDs. Miri or sanitizer runs would be useful for unsafe downcast confidence.
