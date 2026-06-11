# Research: sources/mold/third-party/blake3/src/wasm32_simd.rs

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/blake3/src/wasm32_simd.rs`
Wasm SIMD backend for BLAKE3 on `wasm32`, implementing single-block compression plus 4-way parallel hashing with `simd128`. Core symbols are `DEGREE = 4`, low-level `v128` helpers (`loadu`, `storeu`, rotations, shuffles), `compress_pre`, `compress_in_place`, `compress_xof`, `round`, `hash4`, `hash1`, and `hash_many`. It depends on `core::arch::wasm32::*`, crate constants/types like `IV`, `MSG_SCHEDULE`, `CVWords`, `IncrementCounter`, and `arrayref` macros for fixed-size slicing/transposition. Integration role is an architecture-specific fast path mirroring other SIMD backends; tests only cover transpose/compress/hash-many equivalence via shared crate test helpers. Main risks are heavy `unsafe`, layout assumptions (`transmute`, unaligned loads/stores, array layout casts), `#[target_feature(enable = "simd128")]` call-site correctness, and hand-unrolled rounds/shuffles that are hard to audit; study this alongside the scalar/SSE2 backend to confirm message permutation and lane layout.
