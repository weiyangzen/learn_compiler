# Research: sources/mold/third-party/blake3/src/ffi_sse41.rs

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/src/ffi_sse41.rs`
- Purpose: Rust FFI wrapper for the SSE4.1 backend corresponding to the assembly files above.
- Important symbols: unsafe `compress_in_place`, `compress_xof`, `hash_many`; extern `blake3_*_sse41`; tests conditioned on `crate::platform::sse41_detected()`.
- Dependencies: fixed-size block/CV types from the crate and the linked SSE4.1 C/asm backend.
- Integration role: Rust entry layer to the SSE4.1 implementation used on supported x86 CPUs.
- Risks: if the linked symbol set differs across toolchains/platforms, this wrapper will still compile but fail at link time. Safety again depends on correct dispatch before entry.
- Study notes: this file is the clearest ABI contract for the three large assembly files: argument order, bool width, and output buffer ownership.
