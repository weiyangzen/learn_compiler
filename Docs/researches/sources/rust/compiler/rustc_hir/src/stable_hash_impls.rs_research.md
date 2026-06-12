# Research: sources/rust/compiler/rustc_hir/src/stable_hash_impls.rs

## Purpose
Provides manual `StableHash` implementations for HIR container types where only precomputed owner or attribute hashes should contribute to crate hashing.

## Important APIs/Data Structures
- `StableHash for OwnerNodes<'tcx>` hashes `opt_hash_including_bodies` and ignores `nodes` and `bodies`.
- `StableHash for AttributeMap<'tcx>` hashes `opt_hash` and ignores the concrete map and opaque-definition marker.
- `StableHash for HashIgnoredAttrId` deliberately hashes nothing.

## Control Flow
Each implementation destructures the value, unwraps the relevant precomputed hash, and feeds it to the stable hasher. `HashIgnoredAttrId` is a no-op.

## Dependencies
Uses stable hashing traits from `rustc_data_structures` and HIR container types `OwnerNodes`, `AttributeMap`, and `HashIgnoredAttrId`.

## Integration Points
The crate hash collector relies on these implementations to avoid duplicating detailed HIR hashing and to keep ignored attribute IDs out of stable hashes. Query infrastructure and incremental compilation depend on stable, intentional hash inputs.

## Risks
Both `OwnerNodes` and `AttributeMap` call `unwrap` on optional hashes, so these implementations require collectors to set hashes before hashing. Ignoring fields is correct only because those fields are represented by the precomputed hashes; if that invariant changes, stale incremental results could follow.

## Test/Build Signals
No direct test in this file. Incremental compilation and crate-hash tests are the important indirect signals.
