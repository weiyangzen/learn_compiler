# Research: sources/mold/third-party/blake3/build.rs

Source group: `group-007383-0def464b9802`
Grouped report: `Docs/researches/groups/group-007383-0def464b9802_research.md`

## `sources/mold/third-party/blake3/build.rs`
- Purpose and role: Cargo build script that selects Rust intrinsics, C intrinsics, or handwritten assembly implementations based on target, features, compiler capability, and toolchain quirks, then emits `cargo:rustc-cfg` flags consumed by the crate.
- Important symbols and configuration: feature/env probes include `CARGO_FEATURE_PURE`, `PREFER_INTRINSICS`, `NEON`, `NO_NEON`, `WASM32_SIMD`, and `BLAKE3_CI`; backend builders are `build_sse2_sse41_avx2_rust_intrinsics`, `build_sse2_sse41_avx2_assembly`, `build_avx512_c_intrinsics`, `build_avx512_assembly`, `build_neon_c_intrinsics`, `build_wasm32_simd`; `c_compiler_support()` distinguishes `NoCompiler`, `NoAVX512`, `YesAVX512`.
- Risks and study notes: build behavior is highly branchy and architecture-sensitive; `warn()` becomes fatal in CI; `use_msvc_asm()` and Windows target/toolchain detection are critical for cross-compiles; this file is the main map from Cargo features to low-level object selection and cleanup of generated `.asm` artifacts.
