# Research: sources/mold/third-party/blake3/c/CMakeLists.txt

Source group: `group-007383-0def464b9802`
Grouped report: `Docs/researches/groups/group-007383-0def464b9802_research.md`

## `sources/mold/third-party/blake3/c/CMakeLists.txt`
- Purpose and role: C/C++/ASM build system for the standalone C library, packaging, install rules, SIMD backend selection, and optional oneTBB parallel support.
- Important symbols and configuration: chooses `BLAKE3_SIMD_TYPE` among `amd64-asm`, `x86-intrinsics`, `neon-intrinsics`, and `none`; defines per-compiler SIMD flags (`BLAKE3_CFLAGS_*`), source lists (`BLAKE3_AMD64_ASM_SOURCES`), shared-library export definitions, pkg-config generation, exported CMake package config, and optional `BLAKE3_USE_TBB`/`BLAKE3_FETCH_TBB`.
- Risks and study notes: SIMD choice depends on processor naming, compiler ID, pointer size, and ABI-specific flags, so portability bugs can hide here; TBB support adds C++20, RTTI/exception flag handling, and transitive linkage decisions; this file is the C-build analogue of `build.rs`, but with packaging/install concerns layered in.
