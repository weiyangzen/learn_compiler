# Research: sources/mold/third-party/blake3/c/blake3_portable.c

Source group: `group-007386-a0ee7b56ae66`
Grouped report: `Docs/researches/groups/group-007386-a0ee7b56ae66_research.md`

## `sources/mold/third-party/blake3/c/blake3_portable.c`
- Purpose: scalar, portable reference-quality C implementation of BLAKE3 compression, XOF compression, and `hash_many`.
- Important symbols: `rotr32`, mixing function `g`, `round_fn`, `compress_pre`, `hash_one_portable`, and exported `blake3_compress_in_place_portable`, `blake3_compress_xof_portable`, `blake3_hash_many_portable`.
- Algorithm structure: `compress_pre` loads 16 block words, initializes the 16-word state from chaining value, IV, counter, block length, and flags, then runs the 7 BLAKE3 rounds using `MSG_SCHEDULE`.
- Integration role: baseline implementation used directly when no SIMD backend is available and indirectly as the correctness oracle in tests; NEON single-input fallback also depends on it.
- Study note: `blake3_hash_many_portable` is a simple serial loop over `hash_one_portable`, making it the semantic model for the vectorized batch implementations.
- Risks: because this is the fallback and oracle, any subtle bug here contaminates both the non-SIMD path and many cross-check tests.
