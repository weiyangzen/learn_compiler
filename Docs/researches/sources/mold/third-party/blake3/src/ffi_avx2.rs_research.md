# Research: sources/mold/third-party/blake3/src/ffi_avx2.rs

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/src/ffi_avx2.rs`
- Purpose: Rust FFI wrapper for the AVX2 C backend’s `hash_many` entrypoint.
- Important symbols: unsafe `hash_many<const N: usize>`, extern `blake3_hash_many_avx2`, and the unit test `test_hash_many`.
- Dependencies: crate types `CVWords`, `IncrementCounter`, `BLOCK_LEN`, `OUT_LEN`, plus runtime detection via `crate::platform::avx2_detected()`.
- Integration role: lets the Rust implementation call the external AVX2 wide-hash backend while preserving Rust-side API shape and bounds assertions.
- Risks: no AVX2 `compress_in_place` or `compress_xof` bindings exist here, so callers must know capability asymmetry. Safety depends on CPU-feature gating and correct `N / BLOCK_LEN` interpretation.
- Study notes: the wrapper’s main extra value is asserting `out.len() >= inputs.len() * OUT_LEN`, which the C side does not check.
