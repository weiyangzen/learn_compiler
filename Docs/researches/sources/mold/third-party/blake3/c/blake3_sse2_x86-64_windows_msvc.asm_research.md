# Research: sources/mold/third-party/blake3/c/blake3_sse2_x86-64_windows_msvc.asm

Source group: `group-007387-eabb14a7048d`
Grouped report: `Docs/researches/groups/group-007387-eabb14a7048d_research.md`

## `sources/mold/third-party/blake3/c/blake3_sse2_x86-64_windows_msvc.asm`
- Purpose: MASM/MSVC syntax version of the Windows SSE2 backend, again exporting `hash_many`, `compress_in_place`, and `compress_xof` under both decorated and undecorated names.
- ABI/configuration: uses MASM `PROC`/`ENDP`, `_TEXT`/`_RDATA` segments, and explicit named control-flow labels like `outerloop4`, `final3blocks`, `innerloop2`, and `roundloop1`. Like the GNU Windows file, it preserves Windows nonvolatile XMM registers.
- Important symbols: algorithmically it matches the other SSE2 implementations: 4-way hashing fast path, then 2-way and 1-way cleanup; `BLAKE3_IV*`, `ADD*`, `CMP_MSB_MASK`, and `PBLENDW_*` constants provide IV broadcast, counter stepping, carry detection, and SSE2 blend emulation.
- Dependencies/integration role: toolchain-specific assembly source for MSVC builds; it supplies the same callable surface as the GNU and Unix files without requiring the compiler to lower intrinsics.
- Risks/study notes: this file adds a third near-duplicate implementation, increasing divergence risk. The most useful study tactic is to map the MASM labels back to the logical phases already visible in the C/SSE4.1 code: message transpose, 7 compression rounds, output transpose, then tail handling.
