# Research: sources/mold/third-party/blake3/c/blake3_sse2_x86-64_unix.S

Source group: `group-007387-eabb14a7048d`
Grouped report: `Docs/researches/groups/group-007387-eabb14a7048d_research.md`

## `sources/mold/third-party/blake3/c/blake3_sse2_x86-64_unix.S`
- Purpose: x86-64 SSE2 assembly backend for BLAKE3 on SysV/Apple-style platforms. It exports `blake3_hash_many_sse2`, `blake3_compress_in_place_sse2`, and `blake3_compress_xof_sse2`, plus underscore-prefixed aliases.
- ABI/configuration: ELF builds add `.note.GNU-stack`; CET support is conditionally enabled via `_CET_ENDBR`; Apple switches section directives (`.text`/`.static_data`) versus ELF (`.section .text`/`.rodata`).
- Important symbols: `blake3_hash_many_sse2` is the main 4-way path, with separate 2-input and 1-input tails. Counter vectors are built from `ADD0`, `ADD1`, and `CMP_MSB_MASK`. `BLAKE3_IV`, `BLAKE3_IV_0..3`, and `BLAKE3_BLOCK_LEN` seed the compression state. `PBLENDW_*_MASK` constants emulate SSE4.1-style blending with SSE2 `pand/por`.
- Dependencies/integration role: expects the BLAKE3 “hash many” calling convention shape visible in register/stack use: inputs, input count, block count, key words, counter, increment-counter flag, per-block flags, and output buffer. `compress_in_place` writes back a 32-byte chaining value; `compress_xof` writes 64 bytes.
- Risks/study notes: the 7-round mix is fully unrolled and difficult to audit. Tail handling is duplicated across 4/2/1-lane paths, so behavioral drift is a maintenance risk. Counter carry propagation and final-block flag selection are subtle and worth checking first when studying correctness.
