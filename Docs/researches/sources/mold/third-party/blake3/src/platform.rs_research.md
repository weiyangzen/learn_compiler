# Research: sources/mold/third-party/blake3/src/platform.rs

Source group: `group-007389-6d9fefee0180`
Grouped report: `Docs/researches/groups/group-007389-6d9fefee0180_research.md`

## `sources/mold/third-party/blake3/src/platform.rs`
- Purpose: runtime/static platform selection layer that routes compression/hash-many/XOF work to portable or SIMD backends.
- Important symbols/configuration: `MAX_SIMD_DEGREE` and `MAX_SIMD_DEGREE_OR_2` are cfg-derived compile-time limits; `Platform` enum enumerates available backends (`Portable`, x86 SIMD variants, optional NEON/WASM SIMD); `detect`, `simd_degree`, `compress_in_place`, `compress_xof`, `hash_many`, `xof_many`, and explicit platform constructors provide the dispatch API.
- Dependencies: depends on `portable` as baseline implementation and on backend modules gated in `lib.rs`; x86 detection uses `is_x86_feature_detected!` when `std` is enabled.
- Integration role: central ABI/stability boundary between high-level hashing logic and architecture-specific implementations. `lib.rs` calls `Platform::detect()` and then uses the enum uniformly.
- Risks: safety relies on dispatch correctness. Unsafe backend calls are justified by prior feature detection or compile-time target guarantees. There are test-only feature short-circuits like `no_avx2`, `no_sse41`, etc., which affect detection behavior and are important for coverage.
- Study notes: `xof_many` only has an optimized AVX-512 Unix path in visible code; other platforms loop over `compress_xof`. The byte/word conversion helpers at the end are heavily reused and part of the stable internal data representation contract.
