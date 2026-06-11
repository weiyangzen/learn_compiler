# Research: sources/mold/third-party/blake3/src/ffi_neon.rs

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/src/ffi_neon.rs`
- Purpose: Rust FFI wrapper for the NEON `hash_many` backend plus a Rust-exported portable fallback compressor for C NEON code.
- Important symbols: unsafe `hash_many`, extern `blake3_hash_many_neon`, and `#[no_mangle] extern "C" fn blake3_compress_in_place_portable`.
- Dependencies: NEON backend on the C side, and Rust portable implementation `crate::portable::compress_in_place`.
- Integration role: bridges an asymmetric backend where NEON only implements 4x compression, so Rust provides the scalar portable symbol expected by `blake3_neon.c`.
- Risks: the exported portable symbol is part of the ABI surface and must exactly match the C caller’s expectations. Unlike other wrappers, `hash_many` is not wrapped in an extra `unsafe {}` block because only the FFI call itself is unsafe.
- Study notes: this file is a good example of cross-language dependency inversion: C backend calls back into Rust for missing functionality.
