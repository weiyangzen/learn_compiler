# Research: sources/rust/compiler/rustc_span/src/def_id.rs

## Purpose
`def_id.rs` defines rustc's compact identifiers for crates and definitions, plus the stable hash forms used to refer to those definitions across compilation sessions, metadata, and incremental compilation. It separates local-only definition identities from cross-crate identities and provides a small typed-def-id layer for module definitions.

## Important APIs/Data Structures
- `CrateNum` is a `newtype_index` for crates in the current compiler session; `LOCAL_CRATE` is `CrateNum::ZERO`.
- `DefIndex` indexes a definition within one crate, with `CRATE_DEF_INDEX` reserved for the crate root.
- `DefId { krate, index }` identifies any definition in any loaded crate; `LocalDefId { local_def_index }` guarantees `krate == LOCAL_CRATE`.
- `DefPathHash(Fingerprint)` stores a stable crate-id hash and a crate-local definition-path hash.
- `StableCrateId(Hash64)` hashes crate name, metadata, crate type, and rustc version for cross-session crate identity.
- `StableCrateIdMap` maps stable crate ids back to session-local `CrateNum`s.
- `typed_def_id!` generates typed wrappers such as `ModDefId` and `LocalModDefId`.
- `DEF_ID_DEBUG` is an overridable `AtomicRef` hook for formatting `DefId` debug output.

## Control Flow
Definition ids are constructed either from a session-local pair (`DefId { krate, index }`) or from a local index via `DefId::local` and `LocalDefId::to_def_id`. Callers narrow a general `DefId` through `as_local` or `expect_local`, and crate-root checks use the shared `CRATE_DEF_INDEX`.

Stable hashing never hashes raw session-local ids directly. `DefId::stable_hash` first asks the stable hash context for a `DefPathHash` from `RawDefId`; `LocalDefId` hashes only the crate-local component, and `CrateNum` hashes through the crate root def id's stable crate id. Raw conversions (`to_raw_def_id`, `from_raw_def_id`, `to_raw_def_path_hash`, `from_raw_def_path_hash`) define the interchange format for stable-hash infrastructure.

`StableCrateId::new` builds the crate hash by hashing the textual crate name, sorted and deduplicated `-Cmetadata` values, executable/library kind, and either `RUSTC_FORCE_RUSTC_VERSION` or the configured rustc version string.

## Dependencies
- `rustc_index::newtype_index!` and `Idx` provide compact index types and collection support.
- `rustc_data_structures::stable_hash` supplies `StableHash`, `StableHashCtxt`, raw id wrappers, and `ToStableHashKey`.
- `rustc_data_structures::fingerprint::Fingerprint` and `rustc_hashes::Hash64` store stable hash material.
- `rustc_serialize`, `rustc_macros`, `SpanEncoder`, and `SpanDecoder` provide metadata serialization.
- `AtomicRef` supports swapping the debug printer without embedding compiler-global formatting policy here.

## Integration Points
- The rest of rustc uses `DefId` and `LocalDefId` as the primary definition handles.
- Incremental compilation and metadata depend on `ToStableHashKey` and the raw-id conversion methods.
- `LocalDefId` serialization encodes as `DefId` and decodes with `expect_local`, protecting local-only call paths.
- `define_id_collections!` exposes `DefIdMap`, `DefIdSet`, `LocalDefIdMap`, and `LocalDefIdSet` for compiler data structures.
- The typed module ids are explicitly tied to `rustc_middle::dep_graph::dep_node_key` maintenance.

## Risks
- `DefId` and `LocalDefId` intentionally do not implement ordering; adding ordering would risk incremental-compilation instability.
- The 64-bit `Hash` implementation for `DefId` relies on field layout and entropy placement; changing field order can degrade hash-table behavior.
- `StableCrateId` and `DefPathHash` are hash identities, so collision detection elsewhere is critical to avoid ICEs or miscompilation.
- `expect_local` panics for upstream ids, so callers must use it only after a real locality guarantee.
- `StableCrateId::new` depends on sorted/deduplicated metadata and compiler version input; changing either affects symbol and metadata identity.

## Test/Build Signals
- Builds should catch typed-id serialization and negative trait impl regressions.
- Incremental and metadata tests are the important behavioral signal because stable hashing must not depend on session-local numbering.
- Cross-crate tests should exercise `StableCrateId` collision checks and crate-root conversions indirectly.
- Debug-output consumers can install `DEF_ID_DEBUG`; fallback output remains `DefId { krate, index }`.
