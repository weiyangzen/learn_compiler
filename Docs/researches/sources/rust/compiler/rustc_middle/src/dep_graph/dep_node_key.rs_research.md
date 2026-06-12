# Research: sources/rust/compiler/rustc_middle/src/dep_graph/dep_node_key.rs

## Purpose

This file defines how query keys become dep graph key fingerprints and, when possible, how those fingerprints can be converted back into query keys. It is the bridge between strongly typed query keys and the opaque `DepNode` representation used for incremental compilation.

## Important APIs and Data Structures

- `DepNodeKey<'tcx>`: trait implemented by query key types.
  - `key_fingerprint_style()`: declares whether the fingerprint is `Unit`, `DefPathHash`, `HirId`, or `Opaque`.
  - `to_fingerprint(&self, tcx)`: computes the stable fingerprint stored in `DepNode`.
  - `try_recover_key(tcx, dep_node)`: optionally reconstructs the key for forcing during red-green evaluation.
- Blanket implementation for `T: StableHash + Debug`: defaults to opaque stable hashing with no recovery.
- Specialized implementations for `()`, `DefId`, `LocalDefId`, `OwnerId`, `CrateNum`, `(DefId, DefId)`, `HirId`, `ModDefId`, and `LocalModDefId`.

## Control Flow

For most key types, `to_fingerprint` runs stable hashing through `tcx.with_stable_hashing_context`. For definition-based keys, the specialized implementations use `tcx.def_path_hash` directly so the stored fingerprint can later map back to a current-session `DefId`. The `HirId` implementation combines the owner def path local hash with the `ItemLocalId`, then reconstructs by combining the current stable crate ID with the stored local hash and looking up the owner.

`try_recover_key` returns `None` for opaque keys. The query system treats failed recovery as inability to force the old query, which usually makes dependent nodes red.

## Dependencies

The file depends on stable hashing, `Fingerprint`, HIR ID types, def ID types, `DefPathHash`, `TyCtxt`, `DepNode`, and `KeyFingerprintStyle`.

## Integration Points

`DepNode::construct` calls this trait for every typed query key. `DepKindVTable` records the key fingerprint style inferred from query key types. `TyCtxt::try_force_from_dep_node` ultimately relies on `try_recover_key` implementations for queries that can be forced from a dep node.

## Risks

Specialized fingerprint encodings must remain consistent with their declared `KeyFingerprintStyle`. A recoverable key that accidentally hashes opaquely would reduce incremental reuse; an opaque key declared recoverable could attempt invalid reconstruction. `HirId` recovery assumes the stored local ID fits in `u32` and that the owner still exists in the current crate. The `(DefId, DefId)` optimization is intentionally opaque because the combined hash cannot be reversed.

## Test and Build Signals

Incremental red-green tests are the primary signal: recoverable keys allow green marking without recomputing parent queries. Query forcing failures, excessive red nodes, or ICEs around deleted definitions indicate problems. Build-time specialization support and trait bounds catch many key implementation errors.
