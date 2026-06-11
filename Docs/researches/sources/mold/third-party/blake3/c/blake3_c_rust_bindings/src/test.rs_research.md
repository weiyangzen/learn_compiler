# Research: sources/mold/third-party/blake3/c/blake3_c_rust_bindings/src/test.rs

Source group: `group-007386-a0ee7b56ae66`
Grouped report: `Docs/researches/groups/group-007386-a0ee7b56ae66_research.md`

## `sources/mold/third-party/blake3/c/blake3_c_rust_bindings/src/test.rs`
- Purpose: correctness suite for the Rust bindings, comparing portable/SIMD/TBB-backed C behavior against the reference Rust implementation.
- Important symbols: BLAKE3 flag constants, `TEST_CASES`, `TEST_KEY`, `TEST_KEY_WORDS`, `paint_test_input`, and shared helpers `test_compress_fn`, `test_hash_many_fn`, `test_xof_many_fn`.
- Coverage: validates portable/SSE2/SSE4.1/AVX2/AVX512/NEON low-level functions, `xof_many` AVX-512 behavior on Unix, whole-hasher equivalence for regular/keyed/derive-key modes, update chunking, fuzzed incremental updates, `finalize_seek`, and `reset`.
- Dependencies: heavy use of `reference_impl`; `rand_chacha` provides deterministic fuzz seeds; `ArrayVec` and `arrayref` support fixed-size chunk/parent input packing.
- Integration role: this file is the main guard against ABI mismatches and SIMD path regressions across the C/Rust boundary.
- Risks/study notes: tests intentionally stress counter overflow/carry logic (`0`, `u32::MAX`, `i32::MAX`); pervasive `dbg!` calls will create noisy output and can slow debug test runs, but they make failing SIMD cases easier to localize.
