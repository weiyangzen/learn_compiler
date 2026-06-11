# Research: sources/llvm-project/llvm/test/MC/Mips/macro-ld-sd.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-ld-sd.s`
- Purpose: tests `ld`/`sd` macro behavior on 32-bit MIPS, microMIPS, and native 64-bit MIPS.
- Key config: runs MIPS32r2, microMIPS r2/r6, and MIPS64 n32/n64.
- Important symbols: on 32-bit targets `ld` lowers to paired `lw`, `sd` to paired `sw`; ordering changes when base equals destination (`ld $8, 0($8)` loads high word first into `$9`).
- Integration role: verifies ABI/toolchain-visible pseudo-instruction expansion for 64-bit memory access on non-64-bit ISAs.
- Risks/study notes: aliasing load/store cases are the interesting hazard; microMIPS gets separate encodings but same logical expansion.
