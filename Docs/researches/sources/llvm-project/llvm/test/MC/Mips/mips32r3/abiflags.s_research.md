# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r3/abiflags.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r3/abiflags.s`
Same ABI-flags pattern as earlier files, but for `-mcpu=mips32r3`; the raw section payload changes to `00002003...`, and assembly output must still include `.module fp=32` plus `.set fp=64`. This is a compact ELF metadata regression test tied directly to CPU selection.
