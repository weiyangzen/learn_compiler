# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r3/valid.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r3/valid.s`
Large positive suite for `mips32r3`, effectively proving that r3 preserves the r2-visible instruction surface, encodings, aliases, `SYNC`/`SYNCI` `MCInst` printing, and `rdhwr` printer state behavior. Important symbols/config remain `a:`, `1:`, `g_8`, `.set noat`, and the shared relocation/fixup checks; this is a regression-copy style file, so the main study point is inherited behavior stability across CPU bumps.
