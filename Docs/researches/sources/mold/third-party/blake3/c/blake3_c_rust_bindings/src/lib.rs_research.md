# Research: sources/mold/third-party/blake3/c/blake3_c_rust_bindings/src/lib.rs

Source group: `group-007386-a0ee7b56ae66`
Grouped report: `Docs/researches/groups/group-007386-a0ee7b56ae66_research.md`

## `sources/mold/third-party/blake3/c/blake3_c_rust_bindings/src/lib.rs`
- Purpose: safe-ish Rust wrapper around the C BLAKE3 hasher plus direct FFI exposure for low-level functions.
- Important symbols: constants `BLOCK_LEN`, `CHUNK_LEN`, `OUT_LEN`; `Hasher` wrapper over `ffi::blake3_hasher`; x86 feature probes `sse2_detected`, `sse41_detected`, `avx2_detected`, `avx512_detected`.
- `Hasher` methods mirror the C API: default, keyed, derive-key string/raw constructors; `update`; optional `update_tbb`; `finalize`; `finalize_seek`; `reset`.
- FFI layout: declares `#[repr(C)]` `blake3_chunk_state` and `blake3_hasher`, plus extern symbols for portable, x86, and optional NEON functions.
- Integration role: this is the Rust ABI contract for the C side. Build-time selection happens in `build.rs`, but this file fixes symbol names and struct layouts expected by Rust tests and benches.
- Risks: struct layout must stay exactly synchronized with the C headers/implementation; `new_derive_key` rejects embedded NUL via `CString`, while `new_derive_key_raw` bypasses that restriction; all low-level entry points remain `unsafe` and expose raw pointers directly.
