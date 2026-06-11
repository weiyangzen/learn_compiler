# Research: sources/mold/third-party/blake3/src/rust_avx2.rs

Source group: `group-007389-6d9fefee0180`
Grouped report: `Docs/researches/groups/group-007389-6d9fefee0180_research.md`

## `sources/mold/third-party/blake3/src/rust_avx2.rs`
- Purpose: AVX2-accelerated implementation for 8-way parallel hashing of fixed-size chunk/parent inputs.
- Important symbols: `DEGREE = 8`; low-level wrappers `loadu/storeu/add/xor/set1/set8`; vector rotations `rot16/12/8/7`; `round` is the transposed 8-lane compression round; `transpose_vecs` and `transpose_msg_vecs` rearrange message/state data into SIMD-friendly layout; `load_counters` prepares lane-wise counters; `hash8` processes eight inputs in parallel; `hash_many` batches inputs and falls back to `crate::sse41::hash_many` for leftovers.
- Dependencies: x86/x86_64 intrinsics, shared constants from `crate`, and SSE4.1 backend as the scalar/tail fallback.
- Integration role: selected by `Platform::AVX2` in `platform.rs` for `hash_many`; AVX2 does not expose custom `compress_in_place` here, only wide hashing.
- Risks: heavy unsafe code, pointer casting, prefetching, and manual transposition make this one of the highest-maintenance files. Counter-lane handling via `IncrementCounter` is subtle and validated by shared tests.
- Study notes: the implementation hashes multiple independent chunks/parents rather than one message faster. The transposition strategy is explicitly benchmark-driven; comments note LLVM/codegen tradeoffs and why the compression core is manually inlined.
