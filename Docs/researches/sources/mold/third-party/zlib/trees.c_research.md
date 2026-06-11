# Research: sources/mold/third-party/zlib/trees.c

Source group: `group-007432-63d9e269cc5b`
Grouped report: `Docs/researches/groups/group-007432-63d9e269cc5b_research.md`

## `sources/mold/third-party/zlib/trees.c`
- Purpose: Core deflate-side Huffman tree builder and block emitter. It decides whether to store, use static trees, or use dynamic trees, and encodes literals/matches into pending output.
- Important symbols/configuration: Static metadata arrays `extra_lbits`, `extra_dbits`, `extra_blbits`, `bl_order`; generated/precomputed tables like `static_ltree`, `static_dtree`, `_dist_code`, `_length_code`, `base_length`, `base_dist`; and major routines `_tr_init`, `_tr_tally`, `_tr_flush_block`, `_tr_stored_block`, `_tr_align`, `build_tree`, `gen_bitlen`, `compress_block`, `detect_data_type`. Compile-time switches include `GEN_TREES_H`, `ZLIB_DEBUG`, `FORCE_STATIC`, `FORCE_STORED`, `NO_INIT_GLOBAL_POINTERS`, and `LIT_MEM`.
- Dependencies/integration: Includes `deflate.h`, and conditionally `trees.h`. This file is an internal compression engine component consumed by `deflate.c`; several `_tr_*` symbols form the internal API that the rest of deflate uses.
- Risks: Table-generation logic and the checked-in `trees.h` must stay consistent. Much correctness depends on subtle invariants around heap order, bit reversal, and pending-buffer overlay assertions; release builds lose many `Assert` checks. Behavior also changes materially under compile-time flags.
- Study notes: The main execution path is `_tr_tally()` collecting frequencies, then `_tr_flush_block()` choosing stored/static/dynamic output, with `build_tree()` and `compress_block()` doing the heavy lifting. `detect_data_type()` is a small but easy-to-miss heuristic affecting metadata.
