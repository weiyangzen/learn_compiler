# Research: sources/mold/third-party/blake3/c/blake3_sse41_x86-64_unix.S

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/c/blake3_sse41_x86-64_unix.S`
- Purpose: ELF/Mach-O x86-64 SSE4.1 hand-written assembly for BLAKE3, exporting `blake3_hash_many_sse41`, `blake3_compress_in_place_sse41`, and `blake3_compress_xof_sse41`.
- Important symbols: `blake3_hash_many_sse41` is the 4-way parallel path with scalar fallbacks for 2 and 1 lanes; `blake3_compress_in_place_sse41` updates an 8-word chaining value in place; `blake3_compress_xof_sse41` emits the 64-byte compression/XOF block. Constants in `.rodata` include `BLAKE3_IV`, replicated IV lanes, `ROT16`, `ROT8`, `BLAKE3_BLOCK_LEN`, `ADD0`, `ADD1`, and `CMP_MSB_MASK`.
- Dependencies: relies on SSE4.1/SSSE3-class vector ops such as `pshufb`, `pinsrd`, `pblendw`, plus the SysV x86-64 calling convention. Optional CET landing pads are enabled via `_CET_ENDBR`; GNU stack note is emitted on Linux ELF.
- Integration role: this is the high-performance backend selected by dispatch/build logic when SSE4.1 amd64 assembly is enabled on Unix-like targets.
- Risks: extremely ABI-sensitive; register/stack layout, counter splitting, and final-block flag handling are all manual. The 4-way path and 2/1-lane tails must stay behaviorally identical. Any assembler syntax or CET portability drift can break builds.
- Study notes: the structure maps cleanly to BLAKE3’s 7-round compression schedule. The wide path first transposes four input blocks into SIMD-friendly lanes, runs rounds with shuffle constants, then de-interleaves outputs back to memory.
