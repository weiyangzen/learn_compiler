# Research: sources/mold/third-party/blake3/src/ffi_sse2.rs

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/src/ffi_sse2.rs`
- Purpose: Rust FFI wrapper for the SSE2 backend’s compression, XOF, and `hash_many`.
- Important symbols: unsafe `compress_in_place`, `compress_xof`, `hash_many`; externs for the three SSE2 symbols; tests guarded by runtime feature detection.
- Dependencies: crate platform detection `sse2_detected()` and external C/asm SSE2 implementation.
- Integration role: baseline x86 SIMD backend binding for Rust.
- Risks: same unsafe CPU-feature contract as the other FFI files. Buffer length is only asserted in `hash_many`; single-block routines trust the caller’s fixed-size array references.
- Study notes: compare with `ffi_sse41.rs`; the wrapper layers are nearly identical, suggesting backend differences are purely below the FFI boundary.
