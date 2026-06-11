# Research: sources/mold/third-party/blake3/c/blake3_avx512_x86-64_windows_msvc.asm

Source group: `group-007386-a0ee7b56ae66`
Grouped report: `Docs/researches/groups/group-007386-a0ee7b56ae66_research.md`

## `sources/mold/third-party/blake3/c/blake3_avx512_x86-64_windows_msvc.asm`
- Purpose: Windows/MSVC x86-64 AVX-512 assembly implementation of BLAKE3 low-level primitives, exporting `blake3_hash_many_avx512`, `blake3_compress_in_place_avx512`, and `blake3_compress_xof_avx512` with both decorated and undecorated symbol names.
- Important symbols: `_TEXT` contains the procedures; `_RDATA` defines constants such as `INDEX0/INDEX1` for lane permutation, `ADD0/ADD1/ADD16` for counter vector increments, `BLAKE3_BLOCK_LEN`, and `BLAKE3_IV[_0.._3]`.
- `blake3_hash_many_avx512` is the main wide-path kernel. It handles a 16-way ZMM path first, then falls back through 8-way YMM, 4-way, 2-way, and 1-way tails so one entry point can consume any remaining input count.
- The 16-way loop builds transposed message vectors from 16 independent inputs, performs the full 7-round BLAKE3 compression schedule in SIMD, then retransposes/stores 16 chaining values. Counter incrementing is vectorized with mask registers and carry handling.
- `blake3_compress_in_place_avx512` and `blake3_compress_xof_avx512` are single-block scalar-width entry points using AVX/AVX-512 instructions to accelerate one compression/XOF operation.
- ABI/integration role: must match the C declarations in `blake3_impl.h` and is selected from `blake3_dispatch.c` or exposed to Rust FFI through `src/lib.rs`.
- Visible portability/tooling note: comments show explicit `ml64.exe` syntax workarounds for broadcast memory operands, so the file is tailored to MSVC assembler limitations.
- Risks/study notes: this file is correctness-critical and hard to audit manually because it hand-unrolls the message schedule and tail handling; mistakes would most likely surface around counter carry propagation, flag application on final blocks, register preservation, or tail-path consistency with portable/SSE implementations.
