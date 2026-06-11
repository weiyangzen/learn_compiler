# Research: sources/mold/third-party/blake3/c/blake3_neon.c

Source group: `group-007386-a0ee7b56ae66`
Grouped report: `Docs/researches/groups/group-007386-a0ee7b56ae66_research.md`

## `sources/mold/third-party/blake3/c/blake3_neon.c`
- Purpose: ARM NEON implementation of `hash_many`, with a 4-way vectorized fast path and scalar fallback to the portable compressor for single inputs.
- Important symbols: vector helpers (`loadu_128`, `storeu_128`, rotations, `set1_128`, `set4`), `round_fn4`, transpose helpers, `load_counters4`, `blake3_hash4_neon`, `hash_one_neon`, `blake3_hash_many_neon`.
- Implementation shape: `blake3_hash4_neon` transposes four independent inputs into lane-major vectors, runs seven BLAKE3 rounds using the shared `MSG_SCHEDULE`, then retransposes/stores four outputs.
- Integration role: provides the only NEON backend declared in `blake3_impl.h`, built by `build.rs` when requested or on AArch64, and dispatched from `blake3_dispatch.c` when `BLAKE3_USE_NEON == 1`.
- Visible limitations: `compress_neon` and `hash2_neon` are explicitly TODO; single-input fallback calls `blake3_compress_in_place_portable`, so NEON acceleration only appears in the 4-way batch path.
- Risks/study notes: big-endian ARM is hard-disabled; `rot8_128` contains compiler-specific branches (`__builtin_shufflevector` / `__builtin_shuffle`) that are potentially fragile across compiler versions.
