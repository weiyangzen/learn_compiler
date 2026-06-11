# Research: sources/mold/third-party/blake3/src/lib.rs

Source group: `group-007389-6d9fefee0180`
Grouped report: `Docs/researches/groups/group-007389-6d9fefee0180_research.md`

## `sources/mold/third-party/blake3/src/lib.rs`
- Purpose: main crate implementation of BLAKE3, including public hash APIs, incremental `Hasher`, XOF reader, feature-gated IO/multithreading helpers, and platform dispatch.
- Important symbols/configuration: constants `OUT_LEN`, `KEY_LEN`, `BLOCK_LEN`, `CHUNK_LEN`, `MAX_DEPTH`, IV/message schedule/flag constants; `Hash` wraps 32-byte outputs with constant-time equality and hex conversion; `Output` models a pre-finalization compression state; `ChunkState` hashes within a chunk; `Hasher` manages incremental tree hashing with lazy CV stack merging; `OutputReader` provides extendable output and `Read`/`Seek` integration under `std`.
- Dependencies: internal modules `platform`, `portable`, `join`, `io`, `hazmat`; optional modules selected by cfgs (`traits`, SIMD backends, mmap/rayon support). External crates in visible code include `arrayref`, `arrayvec`, `constant_time_eq`, and optional `zeroize`.
- Integration role: this file is the control plane. All public APIs eventually flow through `hash_all_at_once`, `parent_node_output`, `ChunkState`, and the lazy-merging `Hasher` update/finalize path. `hazmat` and `traits` both extend or wrap types defined here.
- Risks: correctness depends on subtle tree invariants. `update_with_join` enforces subtree legality partly via `hazmat::max_subtree_len`; `finalize`/`finalize_xof` assert `initial_chunk_counter == 0`, so hazmat offset use is segregated. The lazy-merging algorithm is more complex than the reference implementation and is a key area for regression risk.
- Study notes: the core performance idea is `compress_subtree_wide`, which keeps multiple chaining values alive to maximize SIMD parent hashing, not just SIMD chunk hashing. `compress_subtree_to_parent_node` exists to avoid prematurely consuming a potential root node. `OutputReader::fill` amortizes XOF block generation when output is block-aligned.
