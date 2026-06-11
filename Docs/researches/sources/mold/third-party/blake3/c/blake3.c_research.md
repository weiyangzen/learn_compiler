# Research: sources/mold/third-party/blake3/c/blake3.c

Source group: `group-007383-0def464b9802`
Grouped report: `Docs/researches/groups/group-007383-0def464b9802_research.md`

## `sources/mold/third-party/blake3/c/blake3.c`
- Purpose and role: core C implementation of the BLAKE3 hasher state machine, tree hashing, XOF finalization, lazy CV-stack merging, and optional TBB-aware subtree parallel hook points.
- Important symbols and dependencies: key internal pieces are `blake3_chunk_state`, `output_t`, `chunk_state_*`, `output_chaining_value`, `output_root_bytes`, `compress_chunks_parallel`, `compress_parents_parallel`, `blake3_compress_subtree_wide`, `compress_subtree_to_parent_node`, `hasher_merge_cv_stack`, `hasher_push_cv`, `blake3_hasher_update_base`, and `blake3_hasher_finalize_seek`; depends on low-level primitives/macros from `blake3_impl.h`.
- Risks and study notes: this file contains the algorithmic subtlety of the implementation, especially subtree sizing, counter propagation, and the “lazy merging” strategy that avoids prematurely compressing a would-be root; explicit zero-length guards prevent UB from null `memcpy` inputs; `BLAKE3_USE_TBB` changes recursion joining but not public API shape.
