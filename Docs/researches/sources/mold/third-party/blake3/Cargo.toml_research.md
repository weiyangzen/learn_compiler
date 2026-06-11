# Research: sources/mold/third-party/blake3/Cargo.toml

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/third-party/blake3/Cargo.toml`
Purpose: crate manifest for the core `blake3` library. Important symbols/config: package version `1.8.2`; public features include `std`, `neon`, `wasm32_simd`, `rayon`, `mmap`, `zeroize`, `traits-preview`, and internal/testing features like `pure`, `prefer_intrinsics`, `no_sse*`, `no_avx*`, `no_neon`; dependencies include `arrayref`, `arrayvec`, `constant_time_eq`, optional `digest`, `memmap2`, `rayon-core`, `serde`, `zeroize`, and build-dependency `cc`. Dependencies/integration: central feature surface used by the Rust library, `b3sum`, and CI matrix. Risks/study notes: comments explicitly separate stable public features from unstable/internal testing knobs; that distinction matters when reasoning about compatibility.
