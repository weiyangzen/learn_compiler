# Research: sources/mold/third-party/blake3/c/blake3_avx2_x86-64_unix.S

Source group: `group-007383-0def464b9802`
Grouped report: `Docs/researches/groups/group-007383-0def464b9802_research.md`

## `sources/mold/third-party/blake3/c/blake3_avx2_x86-64_unix.S`
- Purpose and role: handwritten Unix x86_64 AVX2 assembly implementation of `blake3_hash_many_avx2`, used as a preferred high-performance backend when selected by the build.
- Important symbols and dependencies: exports both `_blake3_hash_many_avx2` and `blake3_hash_many_avx2`; handles 8-way fast path plus 4/2/1-input tail paths in one routine; embeds constant tables (`ADD0`, `ADD1`, `BLAKE3_IV_*`, `ROT16`, `ROT8`, `CMP_MSB_MASK`); includes Linux GNU-stack note and CET end-branch support.
- Risks and study notes: ABI details, stack alignment, register preservation, and tail-path correctness are all manual; the file is difficult to audit in isolation, so comparing it against `blake3_avx2.c` is the best study path; integration depends entirely on build-script/CMake backend selection.
