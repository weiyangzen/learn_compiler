# Research: sources/rust/compiler/rustc_data_structures/src/sync/worker_local.rs

## Purpose

`worker_local.rs` provides per-worker storage tied to an explicit `Registry`. It lets parallel compiler code allocate one value per registered worker thread and then access only the current thread's slot through `Deref`.

## Important APIs/Data Structures

The main public types are `Registry` and `WorkerLocal<T>`. `Registry::new`, `Registry::register`, and `Registry::current` manage thread association. `WorkerLocal::new`, `WorkerLocal::default`, `WorkerLocal::deref`, and `WorkerLocal::into_inner` allocate, access, and consume cache-aligned per-thread values. Internally `RegistryId`, `RegistryData`, `REGISTRY`, and `THREAD_DATA` store the registry pointer identity and per-thread index.

## Control Flow

A caller creates a `Registry` with a nonzero thread limit, then each participating thread calls `register`. Registration checks capacity under a `parking_lot::Mutex`, stores the registry in `REGISTRY`, and stores the raw registry id plus assigned index in `THREAD_DATA`. `WorkerLocal::new` clones the current registry and builds one `CacheAligned<T>` value per allowed thread. Dereferencing verifies that the current thread belongs to the same registry and then indexes the local array without bounds checks.

## Dependencies

This file depends on `std::cell::{Cell, OnceCell}`, `Arc`, `NonZero`, `parking_lot::Mutex`, `crate::sync::CacheAligned`, and `crate::outline` for the cold panic path.

## Integration Points

The module integrates with rustc's parallel worker setup: worker pools register threads once, and compiler data structures can cheaply access thread-local state without requiring `T: Sync`. `WorkerLocal<T>` implements `Sync` for `T: Send` because accesses are partitioned by registered worker index.

## Risks

Correctness depends on every accessing thread being registered to the same live registry. `RegistryId` is a raw pointer identity and could theoretically be reused, but `WorkerLocal` holds a `Registry` clone to prevent reuse for its own registry. Misregistration panics, duplicate registration panics, and `Deref` uses unsafe unchecked indexing after verification.

## Test/Build Signals

Build coverage must validate `Sync` bounds, thread-local initialization, and `CacheAligned` wrapping. Useful tests would register multiple threads, confirm distinct worker values, verify panics for unregistered or wrong-registry access, and check `into_inner` preserves all allocated slots.
