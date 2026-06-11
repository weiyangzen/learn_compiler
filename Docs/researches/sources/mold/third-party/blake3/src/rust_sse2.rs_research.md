# Research: sources/mold/third-party/blake3/src/rust_sse2.rs

Source group: `group-007389-6d9fefee0180`
Grouped report: `Docs/researches/groups/group-007389-6d9fefee0180_research.md`

## `sources/mold/third-party/blake3/src/rust_sse2.rs`
- Purpose: SSE2 implementation for both single-input compression/XOF and 4-way parallel hashing.
- Important symbols: `DEGREE = 4`; scalar wrappers around SSE2 intrinsics; `g1/g2`, diagonalization helpers, and `compress_pre` implement the transposed compression core; `compress_in_place` and `compress_xof` expose single-block operations; `round`, `transpose_vecs`, `transpose_msg_vecs`, `load_counters`, `hash4`, `hash1`, and `hash_many` cover wide hashing and fallback.
- Dependencies: x86 intrinsics plus crate constants/helpers; no stronger backend fallback is used, so leftovers are handled with local `hash1`.
- Integration role: used directly for `Platform::SSE2`, and also supplies `compress_in_place`/`compress_xof` for x86 platforms lacking SSE4.1/AVX2.
- Risks: large unsafe surface and handcrafted shuffle/blend logic. The file contains a custom `blend_epi16` shim because SSE2 lacks `_mm_blend_epi16`, which is a likely bug hotspot compared to the SSE4.1 version.
- Study notes: this backend is historically important enough that `test.rs` carries a dedicated regression test for a Windows SSE2 register-clobbering bug. The comments emphasize that message permutation layout is tuned around keeping `row1` unrotated.
