# Research: sources/mold/third-party/blake3/src/join.rs

Source group: `group-007389-6d9fefee0180`
Grouped report: `Docs/researches/groups/group-007389-6d9fefee0180_research.md`

## `sources/mold/third-party/blake3/src/join.rs`
- Purpose: abstracts recursive subtree hashing over serial vs Rayon-backed execution.
- Important symbols: `Join` trait mirrors `rayon::join`; `SerialJoin` executes both closures sequentially; `RayonJoin` delegates to `rayon_core::join` behind the `rayon` feature.
- Dependencies: no hashing logic directly, but it is consumed by generic functions like `Hasher::update_with_join`, `compress_subtree_wide`, and `hash_all_at_once`.
- Integration role: keeps the core tree-hashing algorithm generic over execution strategy without forking logic paths.
- Risks: trait bounds require `Send` on closures/results even for serial execution, so the abstraction is intentionally aligned to the parallel case.
- Study notes: the module docs explicitly say this used to be public and was re-privatized as an implementation detail; that explains why the trait is minimal and tightly shaped around current recursion needs.
