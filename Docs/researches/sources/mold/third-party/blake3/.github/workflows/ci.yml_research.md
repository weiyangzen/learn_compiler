# Research: sources/mold/third-party/blake3/.github/workflows/ci.yml

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/third-party/blake3/.github/workflows/ci.yml`
Purpose: main BLAKE3 CI matrix covering Rust library tests, `b3sum`, cross targets, WASM, C/CMake builds, MSRV, Miri, TBB bindings, and release-adjacent build sanity. Important symbols/config: global env `BLAKE3_CI`, `RUSTFLAGS=-D warnings`; extensive feature matrices (`rayon`, `mmap`, `pure`, `prefer_intrinsics`, `no_avx*`, `no_sse*`, `neon`, split stdlibs/toolchains) and many platform-specific jobs. Dependencies/integration: defines the project’s supported feature/target surface and exercises both Rust and C bindings. Risks/study notes: this is the authoritative compatibility map visible in the prompt; it also reveals undocumented/testing-only features are heavily relied on in CI.
