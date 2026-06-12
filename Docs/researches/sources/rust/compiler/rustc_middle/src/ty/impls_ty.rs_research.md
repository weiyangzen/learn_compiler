# Research: sources/rust/compiler/rustc_middle/src/ty/impls_ty.rs

## Purpose

This file contains selected `StableHash` implementations for `rustc_middle::ty`-related data. It focuses on stable hashing of interned raw lists, generic arguments, allocation IDs, and CTFE provenance.

The implementation is performance-sensitive because stable hashing of interned lists appears frequently in incremental compilation and query hashing.

## Important APIs and Data Structures

- `StableHash for &'tcx ty::list::RawList<H, T>` hashes the slice contents and caches the resulting `Fingerprint` in a thread-local map.
- The cache key is `(*const (), StableHashControls)`, combining list identity with the active stable-hash controls.
- `StableHash for ty::GenericArg<'tcx>` hashes the unpacked `GenericArgKind`.
- `StableHash for mir::interpret::AllocId` resolves the allocation through TLS `TyCtxt` before hashing, so the hash reflects the pointed-to global allocation rather than the transient ID.
- `StableHash for mir::interpret::CtfeProvenance` hashes `into_parts()`.

## Control Flow

Raw-list hashing checks a thread-local cache. On a cache hit, it hashes the cached fingerprint into the outer hasher. On a miss, it creates a fresh `StableHasher`, stable-hashes the list slice contents into it, stores the finished fingerprint under the list pointer and hash controls, then hashes that fingerprint into the outer hasher.

`GenericArg` delegates to `self.kind()`, which avoids hashing the low-bit tagged pointer directly and instead hashes the semantic argument kind.

`AllocId` hashing uses `ty::tls::with_opt`. It expects a `TyCtxt` to be available, resolves the ID with `try_get_global_alloc`, and stable-hashes that result. The comment notes this makes allocation hashes stable by content/target rather than ID number.

## Dependencies

The file depends on:

- `rustc_data_structures::stable_hash::{StableHash, StableHashControls, StableHashCtxt, StableHasher}`.
- `rustc_data_structures::fingerprint::Fingerprint` and `FxHashMap`.
- `std::cell::RefCell` for the thread-local cache.
- `crate::{mir, ty}` for allocation IDs, CTFE provenance, raw lists, generic args, and TLS access.
- `tracing::trace` for allocation hash tracing.

## Integration Points

Stable hashing feeds incremental compilation, query keys/results, metadata fingerprints, and dependency graph validation. The raw-list implementation benefits all interned type-system lists such as generic args, type lists, predicates, clauses, and bound variables. `AllocId` hashing integrates with `context/tls.rs`, requiring an active optional `TyCtxt` to resolve allocations.

## Risks

- The raw-list cache is keyed by pointer identity plus hash controls. It assumes interned list contents are immutable for the lifetime of the context.
- The cache is thread-local, so it avoids locking but duplicates work across threads.
- `AllocId` stable hashing expects TLS to contain a `TyCtxt`; otherwise it panics with a message about hashing during HIR lowering.
- Hashing resolved allocations can be expensive or dependency-sensitive if allocation lookup behavior changes.
- Cache invalidation is implicit by thread lifetime and stable-hash controls; adding new controls must preserve key correctness.

## Test and Build Signals

Signals include incremental compilation tests, stable hash validation in debug builds, metadata hashing tests, and perf benchmarks involving large generic lists. The comments cite major compile-time regressions without the raw-list cache, so performance measurements are a key validation signal.
