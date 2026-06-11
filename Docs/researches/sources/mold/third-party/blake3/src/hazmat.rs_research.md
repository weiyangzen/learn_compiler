# Research: sources/mold/third-party/blake3/src/hazmat.rs

Source group: `group-007389-6d9fefee0180`
Grouped report: `Docs/researches/groups/group-007389-6d9fefee0180_research.md`

## `sources/mold/third-party/blake3/src/hazmat.rs`
- Purpose: exposes low-level BLAKE3 tree primitives for callers that need chunk/subtree chaining values instead of only root hashes. It is explicitly for advanced, correctness-sensitive use.
- Important symbols: `HasherExt` adds `new_from_context_key`, `set_input_offset`, and `finalize_non_root`; `max_subtree_len` and `left_subtree_len` encode tree-shape constraints; `Mode` selects regular hash, keyed hash, or derive-key behavior; `merge_subtrees_non_root`, `merge_subtrees_root`, and `merge_subtrees_root_xof` build parent/root outputs; `hash_derive_key_context` derives a `ContextKey`.
- Dependencies: built on `Hasher`, `Platform`, `CVWords`, constants like `CHUNK_LEN/KEY_LEN/OUT_LEN/IV`, and internal helpers such as `parent_node_output` and `hash_all_at_once`.
- Integration role: this is the public “sharp tools” layer above core hashing internals in `lib.rs`, enabling external protocols to reconstruct legal BLAKE3 trees while reusing the crate’s compression logic.
- Risks: misuse is easy. Non-zero offsets must be chunk-aligned and paired only with `finalize_non_root`; invalid subtree grouping can silently produce wrong hashes; merge helpers cannot validate tree shape. The many panic tests show the API relies on assertions for some invariants rather than type-level enforcement.
- Study notes: `max_subtree_len` uses trailing zeros of the chunk index to recover the largest admissible power-of-two subtree at an offset; `left_subtree_len` computes the canonical BLAKE3 left split; `test_grouped_hash`, `test_keyed_hash_xof`, and `test_derive_key` are the best executable examples of correct manual tree assembly.
