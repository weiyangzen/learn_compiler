# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-expansions.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-expansions.s`
- Purpose: assembler regression for microMIPS macro/pseudo expansion, especially `li`, `la`, and large-offset `lw`/`sw`/`lh`/`lhu`.
- Important symbols/config: runs `llvm-mc` for `mipsel-unknown-linux`, `-mcpu=mips32r2`, `-mattr=micromips`; checks expansion into `addiu`, `lui`, `ori`, `addu`, and `%hi/%lo` fixups `fixup_MICROMIPS_HI16`/`LO16` against `symbol`.
- Integration/risk/study notes: validates address materialization paths for immediates, symbol operands, and base+offset forms; useful for studying when the assembler keeps a single instruction versus synthesizing multi-instruction address sequences.
