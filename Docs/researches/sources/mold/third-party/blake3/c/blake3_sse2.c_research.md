# Research: sources/mold/third-party/blake3/c/blake3_sse2.c

Source group: `group-007386-a0ee7b56ae66`
Grouped report: `Docs/researches/groups/group-007386-a0ee7b56ae66_research.md`

## `sources/mold/third-party/blake3/c/blake3_sse2.c`
- Purpose: SSE2 x86 implementation of both single-block compression/XOF and 4-way `hash_many`.
- Important symbols: lane helpers (`loadu`, `storeu`, `addv`, `xorv`, rotations), `g1/g2`, `diagonalize`/`undiagonalize`, `blend_epi16`, scalar-width `compress_pre`, vectorized `round_fn`, transpose helpers, `load_counters`, `blake3_hash4_sse2`, `hash_one_sse2`, `blake3_hash_many_sse2`.
- Implementation shape: single-block compression packs the BLAKE3 state into four `__m128i` rows and manually permutes message words each round; batched hashing transposes four independent inputs into 16 message vectors and runs the full 7-round schedule in parallel.
- Integration role: one of the runtime-dispatched x86 backends in `blake3_dispatch.c`; also reachable from Rust FFI and test/bench code.
- Notable low-level detail: `load_counters` handles incrementing 64-bit counters across four lanes with explicit carry detection, which is a common SIMD correctness hazard and is directly stressed by tests.
- Risks/study notes: SSE2 lacks blend/byte-rotate conveniences, so the implementation relies on custom shuffles and `blend_epi16`; this makes the message permutation logic dense and easy to break during maintenance.
