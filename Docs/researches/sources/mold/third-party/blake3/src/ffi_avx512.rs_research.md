# Research: sources/mold/third-party/blake3/src/ffi_avx512.rs

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/src/ffi_avx512.rs`
- Purpose: Rust FFI wrapper for AVX-512 compression, XOF, wide hashing, and Unix-only wide XOF output.
- Important symbols: unsafe wrappers `compress_in_place`, `compress_xof`, `hash_many`, `xof_many`; externs for the matching AVX-512 symbols; tests for compress/hash_many/xof_many.
- Dependencies: same shared crate types, plus `crate::platform::avx512_detected()`. `xof_many` is `#[cfg(unix)]`.
- Integration role: richest SIMD FFI surface among the visible Rust wrappers, exposing both single-block and many-block AVX-512 routines.
- Risks: all routines are unsafe and rely on external feature detection. `xof_many` requires output length to be a multiple of `BLOCK_LEN`; only a `debug_assert` enforces that.
- Study notes: this file shows the expected Rust-side ABI for the assembly/C backends most clearly, including output buffer ownership patterns.
