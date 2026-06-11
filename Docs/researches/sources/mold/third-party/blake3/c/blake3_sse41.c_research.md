# Research: sources/mold/third-party/blake3/c/blake3_sse41.c

Source group: `group-007387-eabb14a7048d`
Grouped report: `Docs/researches/groups/group-007387-eabb14a7048d_research.md`

## `sources/mold/third-party/blake3/c/blake3_sse41.c`
- Purpose: intrinsic-based SSE4.1 implementation of BLAKE3 compression and 4-way hashing. It is much more readable than the SSE2 assembly and exposes the same logical operations.
- Important symbols/configuration: `DEGREE` is fixed at 4. Core helpers are `loadu`, `storeu`, `addv`, `xorv`, `set1`, `set4`, and the rotate helpers `rot16/rot12/rot8/rot7`. `g1`, `g2`, `diagonalize`, and `undiagonalize` implement the round structure. `compress_pre` builds the 4-row state and performs the 7 rounds for single-block compression. `round_fn` is the 16-vector version used by `blake3_hash4_sse41`.
- Dependencies: relies on `blake3_impl.h` for `INLINE`, `IV`, `MSG_SCHEDULE`, `BLAKE3_BLOCK_LEN`, `BLAKE3_OUT_LEN`, `BLAKE3_KEY_LEN`, and counter helpers; relies on `<immintrin.h>` for SSE4.1/SSSE3 intrinsics such as `_mm_shuffle_epi8` and `_mm_blend_epi16`.
- Integration role: `blake3_compress_in_place_sse41` and `blake3_compress_xof_sse41` are single-block helpers; `blake3_hash_many_sse41` batches inputs 4 at a time via `blake3_hash4_sse41` and falls back to `hash_one_sse41` for leftovers. `transpose_msg_vecs` and `transpose_vecs` are the bridge between per-input byte layout and SIMD lane layout.
- Risks/study notes: `compress_pre` and `round_fn` are manually unrolled and schedule-sensitive, so they are easy to break with “cleanup” edits. `load_counters` uses a sign-bit/XOR compare trick to detect 32-bit carry when constructing four counters. This file is the best reference for understanding the three SSE2 assembly variants, especially the message permutation and transpose logic.
