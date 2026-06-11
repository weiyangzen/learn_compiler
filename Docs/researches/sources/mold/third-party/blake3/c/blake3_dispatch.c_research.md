# Research: sources/mold/third-party/blake3/c/blake3_dispatch.c

Source group: `group-007386-a0ee7b56ae66`
Grouped report: `Docs/researches/groups/group-007386-a0ee7b56ae66_research.md`

## `sources/mold/third-party/blake3/c/blake3_dispatch.c`
- Purpose: runtime CPU-feature detection and dispatch layer selecting the best available BLAKE3 implementation on the current machine.
- Important symbols: `enum cpu_feature`, cached global `g_cpu_features`, x86 helpers `xgetbv`, `cpuid`, `cpuidex`, and dispatcher functions `blake3_compress_in_place`, `blake3_compress_xof`, `blake3_xof_many`, `blake3_hash_many`, `blake3_simd_degree`.
- Feature detection: checks SSE2/SSSE3/SSE4.1/AVX/AVX2/AVX512F/AVX512VL, including OSXSAVE/XGETBV gating so AVX/AVX-512 state is only used if enabled by the OS.
- Concurrency/configuration: optional atomics via `<stdatomic.h>`, Windows interlocked ops, or plain ints; `BLAKE3_TESTING` disables the static cache to allow manual control in tests.
- Integration role: central policy point between public C API and platform-specific backends declared in `blake3_impl.h` and compiled by `build.rs`.
- Visible risks: `blake3_compress_in_place` and `blake3_compress_xof` dispatch on `AVX512VL` alone, while `blake3_hash_many` and `blake3_simd_degree` require both `AVX512F|AVX512VL`; that asymmetry is worth checking even if current CPUs effectively pair them. `blake3_xof_many_avx512` is Unix-only, so Windows always falls back to repeated scalar `compress_xof`.
- Study note: `blake3_xof_many` explicitly guards `outblocks == 0` because the current assembly path always emits at least one block.
